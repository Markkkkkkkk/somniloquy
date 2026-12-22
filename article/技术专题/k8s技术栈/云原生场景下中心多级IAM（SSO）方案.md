---
category: [k8s技术栈]
tag: [云原生,istio,IAM,SSO]
postType: post
status: publish
---
## 现状

传统微服务下的IAM（SSO）方案，要么是使用开源的IAM系统，然后各子系统进行轻量/重量级改造来进行适配，要么是自主研发使用spring security、shiro等权限框架实现统一认证/授权。其中以**Sa-Token**框架较为优秀，大部分关于认证、鉴权等操作均有封装较好的函数，可以实现一行代码调用实现，且有成熟的jar包，各子系统只需要maven引入即可接入中心化IAM实现统一认证鉴权。但云原生场景下的IAM方案有更好的解题方法：

**使用中心化的IAM服务在集群进行部署，然后通过istiogateway或istio-proxy等流量网关，对各子系统服务进行流量劫持过滤，转发到IAM服务进行认证和鉴权。使得各子系统只需要专注业务，不用再关心权限等逻辑，降低研发心智负担，以下是详细说明：**

## 中心认证/鉴权时序图

![image.png](https://image.hyly.net/i/2026/08/20/827b8361d7949fa9ec1f1aa7ca677231-0.webp)

**各子系统改造：**

1. 上k8s或k3s集群，具备中心化初始条件。（istio网关需要依赖集群使用，作为边车存在，降低权限代码对各子业务系统的侵入性）

2. 去掉认证/鉴权相关代码。**注：需要保留数据权限代码，数据权限是通过SQL拼接条件做到的，在中心化/非中心化/RABC/ABAC等场景下都是放到子系统来实现的。**

3. 把关于自己系统的用户列表、角色列表、权限标识（如：eoc:sys:user:add）和需要鉴权、特殊放行的URL汇总成表格发送给IAM团队进行权限添加。

**IAM系统改造**

1. 构建中心化的IAM服务，构建用户、角色、权限字符、URL的认证、鉴权体系。

2. 页面初始化添加各子系统发送过来的权限字符、URL进行用户、角色关联。后期在IAM架构不变的情况下，各子系统如需增删改权限只需在IAM后管页面操作即可，不需要二次开发。

## 多级SSO架构图

![image.png](https://image.hyly.net/i/2026/08/20/c737f5131b0dfe3a19e53419739dff7f-0.webp)

针对全国端、城市端多级项目部署需求，特设计此多级SSO架构图，满足中心端有一整套服务，中心端IAM可以直接在自己portal配置城市端入口，中心端IAM账号可以直接跳转到城市端IAM portal页，实现城市端项目管理。

**关键措施：**

1. 中心端IAM配置城市端IAM地址，每当中心端IAM创建账号访问城市端IAM时，城市端IAM建立默认角色的IAM影子账号。

2. 城市端IAM可以外网部署，接收中心端下发的用户、权限数据。也可以内网部署独立运行。

3. 中心端IAM、城市端IAM是同一套服务，只是可以通过中心端IAM配置城市端IAM地址来形成套娃扩展。

### 影子账号（Shadow User）与 JIT 预置机制详解

#### 为什么必须有“影子账号”？

不能直接把全国端颁发的原始 Token 当作城市端的唯一凭证，核心原因在于**业务系统的本地外键与授权解耦**：

- **数据库外键约束**：城市端业务表（如订单、工单、审批流记录）通常有 `created_by_user_id` 字段，强关联本地 `sys_user.id`。如果不落地一个影子记录，业务表的关联查询和历史审计将出现数据完整性断裂。

- **本地细粒度授权**：全国端 Token 往往只说明“张三是全国安防部巡检员”，但他在“北京城市端”到底是“普通访客”、“具有派单权限的操作员”，还是“只读审计员”，必须依托城市端本地数据库的角色体系进行绑定。

#### JIT（Just-In-Time Provisioning）完整运行时链路

```mermaid
sequenceDiagram
    participant SSO as 城市端 SSO/服务
    participant DB as 城市端本地数据库

    Note over SSO: 1. 收到全国端返回的 ID Token<br/>(包含: sub=CN-10086, name=张三, phone=13800000000)
    SSO->>DB: 2. 检索映射关系：查询 sys_user_federation<br/>(idp_name='national' AND idp_user_id='CN-10086')

    alt 场景 A：已存在该影子用户
        SSO->>DB: 3a. 同步最新属性 (如姓名有变更则 UPDATE sys_user)
        DB-->>SSO: 4a. 取出已绑定的本地 user_id 与角色
    else 场景 B：首次登录 (JIT 触发)
        SSO->>DB: 3b. 冲突检测：查询 sys_user (WHERE phone = '...')
        Note over SSO: 若存在本地同名用户则判定是否关联绑定<br/>若不存在则生成新的本地 user_id (如 BJ-8001)
        SSO->>DB: 4b. 创建影子用户主体 (INSERT INTO sys_user)<br/>user_type='FEDERATED'，密码设为锁定/不可登录状态
        SSO->>DB: 5b. 写入 IdP 映射关系表 (INSERT INTO sys_user_federation)<br/>(user_id=BJ-8001, idp='national', idp_user_id='CN-10086')
        SSO->>DB: 6b. 分配默认权限角色 (INSERT INTO sys_user_role)<br/>(赋默认角色：全国巡检只读组)
    end

    Note over SSO: 7. 组装城市端上下文，签发城市端自己的 JWT Token<br/>(包含本地 user_id=BJ-8001、角色列表，注入给前端或 extauthz 网关)
```

#### 支撑影子账号的数据模型设计

实现该机制推荐将“用户信息”与“三方身份提供商映射”拆为两张表：

##### 本地用户基础表 (`sys_user`)

```SQL
CREATE TABLE sys_user (
    user_id       VARCHAR(64) PRIMARY KEY, -- 城市本地主键 (如 BJ-8001)
    username      VARCHAR(64) UNIQUE,
    real_name     VARCHAR(64),
    phone         VARCHAR(20),
    user_type     VARCHAR(20),             -- LOCAL: 本地创建, FEDERATED: 全国同步的影子账号
    password_hash VARCHAR(255),            -- 影子用户此字段置空或设为不可逆锁定值
    status        TINYINT DEFAULT 1,       -- 1: 正常, 0: 禁用
    created_at    DATETIME
);
```

##### 联合身份映射表 (`sys_user_federation`)

此表专门记录跨系统身份对齐凭据，支持一个本地用户绑定多个外部 IdP：

```SQL
CREATE TABLE sys_user_federation (
    id             BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id        VARCHAR(64) NOT NULL,    -- 关联本地 sys_user.user_id
    idp_name       VARCHAR(32) NOT NULL,    -- 'national_sso'
    idp_user_id    VARCHAR(128) NOT NULL,   -- 全国端 Token 里的 sub / 唯一用户ID
    idp_username   VARCHAR(64),             -- 全国端原始账号名
    raw_claims     JSON,                    -- 留存最近一次全国端下发的原始声明快照
    last_login_at  DATETIME,
    UNIQUE KEY uk_idp_user (idp_name, idp_user_id),
    KEY idx_user_id (user_id)
);
```

#### 影子账号的权限分配模型

新影子账号在城市端落库时，如何确定它在城市端的权限？通常采用两种策略之一或组合策略：

##### 策略一：静态默认角色（Default Role）

- **规则**：所有首次通过全国端下钻进来的用户，城市端一律默认分配一个最基础的保底角色（例如 `national_guest`：只具备城市端公共报表的查看权限，无任何增删改按钮与敏感模块访问权）。

- **提权方式**：若需要更高权限，由城市端管理员在城市端后台将该影子账号指派为管理员或具体岗位角色。

##### 策略二：声明规则映射（Claim-to-Role Mapping）

在城市端 SSO 配置动态解析规则，将全国端 ID Token 中携带的组织架构或全国角色（Claims），自动换算为城市端本地角色：

| 全国端 Claim (groups / scope) | 城市端自动赋予角色 (local_role) | 包含权限说明 |
| --- | --- | --- |
| national_admin | city_super_auditor | 城市端所有业务只读与审计导出 |
| dept:traffic | traffic_operator | 具备城市端交通模块的操作和配置权限 |
| 无法识别的其他 Claim | city_basic_viewer | 仅首页大屏数据概览展示 |

#### 生产落地中的三大边界控制

- **密码与凭据锁定**： 影子用户的 `user_type` 必须标记为受信任联合用户，在城市端的独立登录界面中，**严禁使用密码登录**（即使有人试图通过“找回密码”注入密码也不允许），必须强制通过全国端身份源握手。

- **属性单向覆盖**： 姓名、手机号、所属全国部门等基础资料，每次登录时用全国端最新返回的 Token 字段进行无感静默更新（`UPDATE ... WHERE idp_user_id = ...`）；但城市端分配的本地角色与数据权限不能被覆盖，需保持本地持久化。

- **状态联动与即时阻断**： 全国端删除或停用某个员工后，该员工无法在全国端通过认证，自然无法获取新的全国端凭证下钻城市端；若需实现城市端本地主动封禁，城市端管理员可直接将本地 `sys_user.status` 设为 `0`，`extauthz` 鉴权时如果查到本地影子账号处于禁用状态，即使全国端凭证有效也直接拦截并返回 `403`。

## 附录：各概念详解

### 基础概念

#### 组织与边界概念

##### 领域（Realm）

- **定义**：Keycloak 中的顶级管理隔离边界（相当于逻辑租户）。

- **特性**：

    - Realm 之间的数据完全物理隔离，包括用户、客户端、角色、会话和密钥。

    - **Master Realm**：管理 Realm，仅用于系统管理与创建其他 Realm。

    - **Custom Realm**：业务 Realm，承载具体业务系统的所有配置与用户数据。

##### 客户端（Client）

- **定义**：向 SSO 申请用户认证与授权的应用实体（如 Web 前端、移动端 App、后端微服务或第三方 API）。

- **分类**：

    - **Public Client**：无法安全保管凭证的前端单页应用（SPA）或移动 App，认证时必须使用 PKCE（Proof Key for Code Exchange）机制。

    - **Confidential Client**：部署在受信服务端、可妥善保管密钥（Client Secret）的后端服务。

    - **Bearer-only Client**：只验证 Token、不发起登录重定向的无状态 API 资源服务。

#### 身份主体与权限组织

##### 用户（User）

- 认证体系中的核心实体，包含基本资料（用户名、邮箱、手机号）、凭证（密码、OTP、WebAuthn 密钥）以及自定义扩展属性（Attributes）。

##### 用户组（Group）

- 具备层级结构的组织单元（如部门架构）。

- 组可直接关联角色或属性，组内用户自动继承组的角色映射与属性，降低大规模权限分配成本。

##### 角色（Role）

Keycloak 将角色明确划分为两级：

- **Realm Role**：全局领域级角色，代表跨客户端生效的全局身份（如 `admin`、`auditor`）。

- **Client Role**：客户端专属角色，仅在特定 Client 上下文生效（如 `accounting-client` 内的 `invoice-approver`）。

- **Composite Role（复合角色）**：聚合型角色，包含多个 Realm Role 或 Client Role，指派复合角色时自动获得其下属所有角色。

#### 统一服务的数据模型设计

```mermaid
flowchart TD
    Realm["领域 Realm/Tenant<br/>(顶层租户/域隔离，如: 停车域、充电商户域)"]
    Client["客户端 Client/App<br/>(具体应用端，如: acp-admin-web, acc-app-api)"]
    Role["角色 Role"]
    Perm["资源/权限 Permission"]
    User["用户 User"]
    Menu["类型: MENU<br/>(前端路由与页面)"]
    Button["类型: BUTTON<br/>(界面操作按钮)"]
    Api["类型: API<br/>(网关鉴权规则: Method + Path)"]

    Realm -->|"1:N"| Client
    Client -->|"1:N"| Role
    Client -->|"1:N"| Perm
    User -->|"多对多 (User_Role)"| Role
    Role -->|"绑定 (Role_Permission)"| Perm
    Perm --> Menu
    Perm --> Button
    Perm --> Api
```

##### 实体定义与字段裁剪

- **租户/领域（Tenant / Realm）**：

    - 替代 Keycloak 的 Realm，作为顶层隔离边界。

    - 包含字段：`tenant_id`、`tenant_name`、`jwt_secret`（独立签名密钥）、`status`。

- **应用/客户端（Application / Client）**：

    - 标识具体的前端工程或接入端。

    - 包含字段：`client_id`、`client_secret`、`tenant_id`、`token_ttl`、`redirect_uris`。

- **统一资源项（Resource / Permission）**：

    - 将“菜单”、“按钮”、“后端接口”统一抽象为同一种资源记录，使用 `type` 字段进行类型区分：

        - `MENU`：前端路由路径、图标、组件标识、展示层级（`parent_id`）。

        - `BUTTON`：按钮操作标识（如 `order:export`、`user:create`）。

        - `API`：网关鉴权规则，包含请求方法（`GET/POST/PUT/DELETE`）与匹配路径（如 `/api/v1/orders/*`）。

    - 建立层级关联关系：一个 `MENU` 下可挂载多个 `BUTTON`，一个 `BUTTON` 可绑定 1 到 N 个对应的后端 `API` 规则。

- **角色与授权（Role & Policy）**：

    - `Role`：所属 `client_id` 与 `tenant_id`。

    - `Role_Permission` 关联表：直接决定角色拥有的菜单树、按钮列表以及网关允许透传的 API 列表。

#### 身份接入与集成概念

##### 身份提供商（Identity Provider / IdP）

- **定位**：**身份认证委托代理（Federation Gateway）**。

- **机制**：当用户在当前 SSO 登录时，系统将认证请求重定向到外部权威认证中心（如 Google、企业微信、飞书、钉钉、Azure AD、外部 SAML/OIDC IdP）。也可用于中心端、城市端多级SSO场景。

- **特点**：当前 SSO 系统不持有用户密码凭据，只通过协议信任完成登录并映射至本地影子用户（Shadow User）。

##### 用户联盟 / 用户联合（User Federation / Storage Provider）

- **定位**：**外部数据源同步与直连认证**。

- **机制**：SSO 直接连接外部集中账号存储系统（如企业内部 LDAP、Active Directory 或业务数据库）。

- **特点**：用户在当前 SSO 界面直接输入账号密码，SSO 代理调用外部 LDAP/AD 执行鉴密，支持懒加载（按需拉取）或周期性全量/增量同步。

#### 核心服务端点（Protocol Endpoints）

标准 OIDC 协议运行依赖以下核心接口：

- **Discovery Endpoint (`/.well-known/openid-configuration`)**：公开当前 SSO 服务的元数据与所有端点地址。

- ~~**JWKS Endpoint (`/protocol/openid-connect/certs`)**：公开公钥集，供业务系统在本地离线验签 JWT，无需每次请求验证都打到 SSO。~~

- **Authorization Endpoint (`/auth`)**：处理登录跳转与授权码分发。

- ~~**Token Endpoint (`/token`)**：通过 Code、Refresh Token 或 Client Credentials 换取令牌。~~

- **Introspection Endpoint (`/introspect`)**：校验令牌有效性（多用于不透明 Token 或即时吊销检测）。

- **Userinfo Endpoint (`/userinfo`)**：根据 Access Token 返回用户详细信息。

### IAM服务

IAM服务为对外提供统一认证/鉴权的服务。目前由keycloak和extauthz扩展服务统一组成。

#### keycloak的局限

在SSO项目建设初期，原方案设计者本意是想通过keycloak来统一实现中心化认证/鉴权，但在建成过程中、建成之后发现keycloak并不能满足RBAC场景下的所有权限需求。keycloak只有用户的认证、应用client级别的鉴权。并没有常规场景下对角色、菜单、按钮URL细粒度的鉴权控制，所以自研了extauthz服务与keycloak相结合共同实现IAM的统一认证/鉴权。

目前的路径为：登录之后先去keycloak认证用户合法性，跳转到IAM portal页，选中子系统（应用client）跳转，会到keycloak里判断下该用户是否有client权限，有则跳转到子系统，之后子系统内所有菜单、按钮URL权限则由extauthz控制。

**鉴于此情况，就在思考，keycloak是否还适合目前云原生场景下细粒度的RBAC+ABAC权限控制，是否还要部署keycloak服务、keycloak专属MySQL数据库，然后再配备extauthz服务、extauthz数据库来组合成完整的IAM服务。**

**自己使用外部中间件的心得是，如果外部独立中间件可以通过简单的配置来解决整体服务某项问题的话，那么我是乐意使用的，中间件可以提供插件化能力，装上即可，不会与集群现有能力强耦合。如果中间功能有残缺，还需自己给安个支架辅助满足自己要求的话，就对使用这个中间件存疑，不优雅，除非它有特别不可或缺的能力，自己实现不了。所以鉴于此，特给出了以下extauthz独立成为IAM服务提供统一认证/鉴权的方案：**

**extauthz服务可以通过利用Sa-token的能力，快速构建认证/鉴权功能，然后独立对外统一提供使用，就不在使用keycloak，extauthz自己独立成为SSO核心服务。关于Sa-token极简API的例子可以参照下文具体说明。**

#### Istio-proxy改为IstioGateway

目前Istio网关鉴权是通过注入到每个需要鉴权的服务形成Istio-proxy边车来实现的，Istio-proxy边车每个占约150M内存，在传统spring镜像服务场景下，每个spring服务占用5G左右内存，启动时间在5分钟左右，相比之下Istio-proxy的内存占用还算尚可。但是在全面拥抱Native镜像，使用quarkus进行改造后 ，每个服务将会占约50M内存，启动时间在10ms以内，那么Istio-proxy的边车就略显沉重了，故由每个需要鉴权的服务都有一个Istio-proxy边车来充当网关，提升到由集群统一网关IstioGateway来进行路由的鉴权过滤就很有必要了。此项改造并不会影响原来子系统的逻辑，子系统不需要任何改造，无感知的。使用Istiogateway还有一个好处是集群整体性能开销最小。脏流量和越权请求在集群边缘就被直接丢弃，根本进不到内网，减少内网压力。

在最初使用Istio-proxy，并没有直接使用IstioGateway是有历史原因的。K8s集群部署时，最初运维人员是选择Ingress-nginx-controller作为集群的统一网关去使用的，在后来做SSO时，当时的执行人为了省事，没有去改Ingress-nginx的入口，就直接在每个鉴权服务侧注入边车了。在当时的场景下这并没有直接的错误，但是从长远来看是不合适的。特别是随着全服务quarkus改造后，问题就越发明显了。

改为IsitioGateway也非常简单，主要有以下几个步骤：

##### 集群统一网关入口由Ingress-nginx-controller改为IstioGateway

这个需要把ACC、ACP所有涉及服务的Ingress文件改为Istiogateway的入口文件，此项工作技术难度尚可，略微繁琐，略微难度的重复性劳动。

##### AuthorizationPolicy修改

原来是每个需要鉴权的服务都需要开启Istio注入，并为每个服务编写对应的AuthorizationPolicy文件，改为Istiogateway之后，只需要编写一个AuthorizationPolicy文件即可，示例如下：

```YAML
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: gateway-extauthz-policy
  namespace: istio-system # ⚠️ 注意：通常 Ingress Gateway 部署在 istio-system 命名空间，策略需要和它同命名空间
spec:
  selector:
    matchLabels:
      istio: ingressgateway # ⚠️ 核心改变：拦截目标变成了 Istio 统一网关，不再是特定的业务 Pod
  action: CUSTOM
  provider:
    name: micro-extauthz
  rules:
    - to:
        - operation:
            paths: 
              - "/berth/add"
              - "/berth/berthOnline"
              - "/berth/import"
              - "/parkEoc/updateAuditStatus"
              - "/bacb/park/lightbox/channels/upsert"
      # ⚠️ 强烈建议追加 hosts 过滤，否则网关上所有域名的同名路径都会被拦截
      when:
        - key: request.headers[host]
          values: ["api.your-domain.com", "acb.your-domain.com"]
```

**原因**：`AuthorizationPolicy` 的核心作用是“将规则绑定到特定的目标工作负载上”。

- **之前的设计**：你的策略绑定在 `serving.knative.dev/service: api-acb` 这个特定的业务 Pod 上（网格内拦截）。

- **现在的设计**：你需要把策略绑定到统一网关上（边缘拦截）。因为网关承载了整个集群所有的流量，如果你不加上精细的过滤条件，**所有的请求（包括前端静态资源、无需鉴权的系统）都会被强行发往 extauthz 导致误拦截。**

#### IAM外部系统对接

##### 作为服务提供方（SP） —— 接入外部 SSO（如企业微信、钉钉、Okta）

**业务诉求**：想让员工或客户用外部 SSO 的账号，直接登录进入停车（ACP）或充电（ACC）平台管理后台。

**架构原则**：**“外部换内部” (Token Exchange)**。坚决不要让 Istio 网关和业务子系统去认识外部 SSO 的 Token，你的系统内部永远只流通你自己的 JWT。

###### IAM 引擎需要做的改造（核心在 Auth 服务，网关无需改造）

- **前端改造**：登录页增加一个“使用 xxx 登录”的按钮。点击后，重定向到外部 SSO 的授权页面。

- **新增回调接口 (Callback API)**：在统一 SSO 后端服务中，新增一个接口（如 `GET /api/v1/auth/callback/ext-sso`）。接收外部 SSO 登录成功后跳回来带的 `Authorization Code`。

- **票据置换与用户映射（关键代码逻辑）**：

    1. 拿 `Code` 去请求外部 SSO，换取外部的 `Access Token` 和 `UserInfo`（拿到外部用户的手机号、邮箱或 UnionID）。

    2. **JIT (Just-In-Time) 机制**：拿手机号去你的 `sys_user` 表里查。

        - 如果查到了，说明是老用户（比如 `user_id = 1001`）。

        - 如果没查到，自动在 `sys_user` 表里新建一条记录，并赋予一个基础角色（如“访客角色”），得到新的 `user_id = 1002`。

    3. **签发内部 Token**：用查到或新建的内部 `user_id`，利用你自己的私钥，签发你系统内部的标准 JWT。返回给前端。

- **Istio / extauthz 网关**：**代码 0 修改**。网关收到的依然是你内部签发的 JWT，照常解析、查 Redis 权限、放行。

###### 对方（外部 SSO）需要做的配合

对方是标准 OIDC / OAuth2.0 提供方，他们基本不需要写代码，只需在他们的管理员后台做配置：

- **注册你的应用**：在外部 SSO 后台建一个应用，生成 `Client ID` 和 `Client Secret` 交给你。

- **配置回调白名单**：把你刚才写的那个回调接口 URL（`/api/v1/auth/callback/ext-sso`）填入对方的配置域中，防止授权劫持。

##### 作为身份提供方（IdP） —— 别人的系统接入你的 IAM

**业务诉求**：统一 SSO 引擎已经非常完善，现在有第三方的合作商家、或者公司新收购的独立系统，希望实现“使用 ACP/ACC 平台账号一键登录”。

**架构原则**：**IAM 必须演进为标准的 OAuth 2.0 / OIDC Server**。

###### 你的 IAM 引擎需要做的改造（全量支持 OAuth 2.0 标准）

你需要在你的 SSO 引擎后端增加标准协议接口和对应的数据库表：

- **新增客户端管理表 (`oauth2_registered_client`)**：用来登记谁接入了你。字段包括 `client_id`, `client_secret`, `redirect_uris`, `scopes`。

- **实现四大标准接口**：

    1. `GET /oauth2/authorize`：这是前端页面。如果用户未登录，展示你的标准登录页；如果已登录，展示**授权确认页**（“XXX 申请获取你的个人信息，是否同意？”）。

    2. `POST /oauth2/token`：接收第三方用 `Code` 来换取 Token 的请求。你需要给第三方下发 `Access Token` 和 `id_token`。

    3. `GET /oauth2/userinfo`：第三方拿到 Token 后，调用这个接口获取你的用户基础信息（如用户 ID、昵称）。

    4. `GET /.well-known/openid-configuration`：(可选但强烈推荐) 暴露你的 OIDC 发现端点和 JWKS 公钥，方便大型第三方系统自动对接。

客户端管理表 (oauth2_registered_client) 里面存什么？核心结构如下：

| client_id (客户端ID) | client_secret (密钥) | redirect_uris (合法回调地址) | scopes (允许申请的作用域) | is_first_party (是否内部系统) |
| --- | --- | --- | --- | --- |
| acp_parking_web | xxxxxx | https://parking.com/callback | all | **1 (是)** |
| acc_charging_app | yyyyyy | app://charging/callback | all | **1 (是)** |
| external_partner_a | zzzzzz | https://partner.com/auth | read_user_info, read_parking | **0 (否)** |

**为什么要区分 ****`is_first_party`****？** 内部系统（停车、充电）是绝对可信的；外部合作方的系统是不可信的。这个字段决定了用户登录时**要不要弹出“授权同意页”**。

认证与鉴权中，这张表的完整流转逻辑（Step-by-Step）

步骤 1：客户端发起登录请求，校验回调地址（防伪造）

- **动作**：合作方 A 的网页发现用户没登录，重定向到你的 IAM 登录中心，URL 长这样： `GET https://你的IAM.com/oauth2/authorize?client_id=external_partner_a&redirect_uri=https://partner.com/auth&response_type=code`

- **IAM 引擎逻辑（查表）**：

    1. IAM 拿到 `client_id=external_partner_a`，去 `客户端管理表` 里查。如果查不到，说明是非法接入，直接报错。

    2. IAM 核对传过来的 `redirect_uri` 是否与表里登记的地址完全一致。如果不一样（比如黑客把回调地址改成了黑客的网站），直接报错拦截。

步骤 2：用户输入账密与授权确认（区别对待内部/外部）

- **动作**：用户在你的 IAM 页面上输入账号密码，验证成功（确认是“张三”）。

- **IAM 引擎逻辑（查表区分）**：

    1. IAM 查表发现 `external_partner_a` 的 `is_first_party = 0`（外部系统）。

    2. IAM 必须中断重定向，**展示一个授权页面**：“【合作方A】正在申请获取您的基本信息和停车记录，是否同意？”（就像你用微信登录京东时弹出的那个授权页）。

    3. 如果是你的停车系统（`acp_parking_web`，`is_first_party = 1`），**不弹授权页**，直接无感生成 Code 跳回停车系统。

步骤 3：换取 Token 并校验身份（防抵赖）

- **动作**：合作方 A 拿到了你发给他的授权码（Code），他在后台服务器向你发起请求换取真正的 Token： `POST https://你的IAM.com/oauth2/token` (带着 `client_id=external_partner_a`, `client_secret=zzzzzz`, `code=xxx`)

- **IAM 引擎逻辑（查表鉴权）**： IAM 拿着传过来的 `client_secret` 与 `客户端管理表` 里的密码比对。对上了，才认为真的是“合作方A”的服务器发来的请求，随后签发 JWT (Access Token)。

**到了 extauthz 网关层，该怎么做权限控制？**

当外部系统拿到了你的 JWT，他们有两种用法。第一种是只拿 Token 里的 `user_id` 去登录他们自己的系统，这与你无关。第二种是，**他们带着这个 Token，来调你的业务 API（比如查询张三的停车记录）**。

这个时候，你的 Istio `extauthz` 网关就需要进行“双重鉴权”了。这也是为什么 IAM 必须管理客户端的原因。

**场景冲突：** 张三是你的超级管理员，拥有所有菜单权限。但是，张三用“合作方A”的系统登录了。“合作方A”带着张三的 Token 试图调用你的 `DELETE /api/v1/parking-lots/1`（删除停车场接口）。 如果网关只查“张三”的权限，那么验证会通过，停车场就被外部系统删除了！这是绝对的安全灾难。

**网关的正确鉴权逻辑（结合 Client Scopes）：**

1. 外部系统拿着 JWT 请求网关。

2. `extauthz` 解析 JWT。标准的 OAuth2 JWT 里不仅有用户是谁（`sub: 1001`），还有**这是哪个客户端申请的 Token（****`aud: external_partner_a`****，或者 ****`scope: read_parking`****）**。

3. `extauthz` 的校验规则变成：

    - 第一层：当前【客户端（合作方A）】是否有权调用这个 API？（根据表里的 `scopes` 字段，发现它只有 `read` 权限，没有 `delete` 权限）。

    - 第二层：当前【用户（张三）】是否有权调用这个 API？

4. 因为第一层客户端权限验证失败，网关直接返回 403 Forbidden，保护了你的核心数据。

###### 对方（外部系统）需要做的改造

对方变成了标准的 OAuth 2.0 Client，他们需要：

- 找你申请分配 `client_id` 和 `client_secret`。

- 在他们自己的系统中编写重定向到你的 `/oauth2/authorize` 的逻辑。

- 拿到你的 JWT 后，解析出唯一标识，在他们自己的数据库里做账号映射。

##### 机器对机器（M2M）的纯接口调用接入

**业务诉求**：除了页面登录，外部合作方需要直接通过 HTTP API 调用 K8s 集群内停车或充电子系统的数据（比如同步某个停车场的可用车位）。

这是 `extauthz` 网关唯一需要配合改造的地方，因为这种请求**没有人类用户，只有应用**，传统的基于“菜单/按钮”的 RBAC 行不通了。

###### 改造方案：Client Credentials (凭证模式) + 接口白名单

1. **统一 SSO 引擎改造**：

    - 外部商家申请 `AppKey` (client_id) 和 `AppSecret` (client_secret)。

    - 管理员在IAM后台为这个 `AppKey` 分配**接口级权限**（比如只允许调用 `GET /api/v1/parking-lots/{id}/status`）。

    - 对方调用你的 `/oauth2/token` 接口（grant_type=client_credentials），SSO 签发一个特殊的 JWT（里面没有 `user_id`，只有 `client_id`，角色变成了 `client_role`）。

2. **Istio extauthz 网关改造**：

    - 当请求到达 `extauthz` 时，解析 JWT。

    - 如果发现是机器 Token（没有 `user_id`），就不去查前端菜单生成的权限树，而是去 Redis 查这个 `client_id` 绑定的 **API 访问白名单**。

    - 验证 URL 通过后，在发给下层微服务的 Header 里，透传 `X-App-Id: xxx` 而不是 `X-User-Id`。

    - 底层的微服务同样通过 AOP 拦截器识别这个 Header，执行对应的数据权限隔离逻辑。

### 用户、角色、权限标识、URL关系详解

在RABC架构下的认证鉴权体系，用户、角色、权限标识、URL链接他们之间的关系都是**多对多**的关系。权限标识符是给前端鉴权用的，例如：acc:system:user:add，结构为  系统标识：菜单标识（可多级菜单用冒号多级连接）：按钮标识，URL为后端具体请求路径给后端鉴权使用。再次说明，权限标识与URL链接是**多对多**关系，因为前端一个按钮或菜单，可能需要调用多个接口，一个接口也可能会在多个权限标识下添加。

用户、角色、权限标识、URL在页面如何实现关联及效果，可以参照[若依后管](https://vue.ruoyi.vip/system/menu)页面：

![image.png](https://image.hyly.net/i/2026/08/20/b2dc5c4141c8ea4bb0536707deb354b1-0.webp)

### Sa-Token示例

#### 极简 API

Sa-Token 的核心设计理念就是“极简 API”。它将复杂的 Token 生成、上下文解析、会话管理以及权限校验逻辑，全部封装在了 `StpUtil` 等全局工具类中。开发者在业务代码中不需要注入复杂的依赖，也不需要编写冗长的判断逻辑，只需要在需要控制权限的地方调用一行静态方法。如果不满足条件，框架会自动抛出异常并被全局异常处理器接管，从而实现极其干净的代码结构。

```Java
import cn.dev33.satoken.stp.StpUtil;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/user")
public class UserController {

    // 1. 登录认证：一行代码完成 Token 生成、写入 Cookie、Session 创建等一系列操作
    @RequestMapping("/doLogin")
    public String doLogin(long userId) {
        StpUtil.login(userId);
        return "登录成功，Token 已下发";
    }

    // 2. 状态拦截：一行代码校验当前请求是否已登录，未登录会自动抛出 NotLoginException
    @RequestMapping("/info")
    public String userInfo() {
        StpUtil.checkLogin(); 
        return "这是只有登录后才能看到的用户信息";
    }

    // 3. 角色鉴权：一行代码校验当前登录账号是否拥有指定角色，不具备会抛出 NotRoleException
    @RequestMapping("/admin-panel")
    public String adminPanel() {
        StpUtil.checkRole("admin"); 
        return "欢迎进入后台管理系统";
    }

    // 4. 权限鉴权：一行代码校验是否有特定操作权限，不具备会抛出 NotPermissionException
    @RequestMapping("/delete")
    public String delete() {
        StpUtil.checkPermission("user:delete"); 
        return "删除成功";
    }
}
```

#### 极简中心化IAM引入

在分布式的微服务架构下，各子系统无需各自实现一套复杂的登录和鉴权逻辑。Sa-Token 提供了高度成熟的 Starter 依赖，各业务子系统只需通过 Maven 引入核心包以及与 Redis 的整合包，并将 Redis 地址指向中心化 IAM（身份与访问管理）服务所使用的共享缓存池。引入后，子系统即可自动识别由 IAM 中心签发的 Token，实现无缝的统一登录（SSO）和统一鉴权，开箱即用。

**Maven 依赖：**在各子系统的 `pom.xml` 中引入以下依赖（以 Spring Boot 3.x 为例）：

```XML
<!-- 1. 引入 Sa-Token 核心 Starter -->
<dependency>
    <groupId>cn.dev33</groupId>
    <artifactId>sa-token-spring-boot3-starter</artifactId>
    <version>1.38.0</version>
</dependency>

<!-- 2. 引入 Sa-Token 整合 Redis 的依赖（中心化 IAM 共享状态的关键） -->
<dependency>
    <groupId>cn.dev33</groupId>
    <artifactId>sa-token-redis-jackson</artifactId>
    <version>1.38.0</version>
</dependency>

<!-- 3. 提供 Redis 连接池支持 -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
</dependency>
```

**配套的接入配置（application.yml）：** 子系统引入 jar 包后，只需在配置文件中将状态存储指向 IAM 所在的中心化 Redis 即可完成接入：

```YAML
spring:
  data:
    redis:
      # 这里指向中心化 IAM 系统使用的同一台 Redis，以此实现 Token 状态共享
      host: 192.168.100.52 
      port: 6379
      password: your_password

sa-token:
  # Token 名称 (必须与中心化 IAM 下发的 Token 名称保持一致)
  token-name: Authorization
  # token 有效期，单位s 默认30天
  timeout: 2592000
  # 是否尝试从 header 中读取 Token
  is-read-header: true
```

**但我们已经有了extauthz来做统一认证/网关，所以这里只用到极简API即可。**

### IstioGateway或Istio-proxy网关使用示例

这里以istio-proxy为例：

1. 首先在需要进行鉴权的服务helm里开启istio注入。

![image.png](https://image.hyly.net/i/2026/08/20/88420e4601201347e0ba104de9bda643-0.webp)

2. 其次编写**AuthorizationPolicy**文件，添加需要拦截的URL和转发到IAM服务的名字。

```YAML
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  annotations:
    {{- if .Values.global.autoscaling.isSyncWave }}
    argocd.argoproj.io/sync-wave: {{ .Values.global.autoscaling.apiAcb.syncWave | quote }}
    {{- end }}
  name: api-acb-custom
  namespace: {{ .Values.global.app.ACBNamespace }}
spec:
  selector:
    matchLabels:
      serving.knative.dev/service: api-acb
  action: CUSTOM
  # IAM服务的提供者，这里是micro-extauthz
  provider:
    name: micro-extauthz
  rules:
    - to:
        - operation:
            # 需要哪些路由进行拦截转发到IAM服务，理论上这里要写/**，所有的都需要鉴权。
            paths: [ "/berth/add","/berth/berthOnline","/berth/import","/parkEoc/updateAuditStatus","/bacb/park/lightbox/channels/upsert" ]
   
```

3. 最后集群装istio的命名空间找到istio配置文件，添加istio extensionProviders。如果没有特殊修改是按照istio官方脚本装的，那就是在istio-system命名空间下。

```YAML
---
apiVersion: v1
data:
  mesh: |-
    extensionProviders:
    # 必须与AuthorizationPolicy文件里的IAM服务名字一致。
    - name: "micro-extauthz"
      envoyExtAuthzHttp:
        # IAM服务在集群里的具体地址
        service: "micro-extauthz.acb-standard-dev.svc.cluster.local"
        port: "80"
        # 访问各子系统的URL经istio网关拦截后转发给IAM服务携带的header
        includeRequestHeadersInCheck: ["Authorization","Session-Id","content-type","accept","enableStatus"]
        # 核心在这里！istio Envoy 会把请求发到IAM服务（extauthz）这个确切的 URL 上进行鉴权，然后返回是否通过。
        pathPrefix: "/auth/verify" 
    defaultConfig:
      proxyMetadata:
      PROMETHEUS_SCRAPE_PATH: "/metrics"
      PROMETHEUS_ADDRESS: "prometheus-k8s.monitoring.svc.cluster.local:9090"
      discoveryAddress: istiod.istio-system.svc:15012
    defaultProviders:
      metrics:
      - prometheus
    enablePrometheusMerge: true
    rootNamespace: istio-system
    trustDomain: cluster.local
  meshNetworks: 'networks: {}'
kind: ConfigMap
metadata:
  annotations: {}
  labels:
    app.kubernetes.io/instance: istio
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: istiod
    app.kubernetes.io/part-of: istio
    app.kubernetes.io/version: 1.26.2
    helm.sh/chart: istiod-1.26.2
    install.operator.istio.io/owning-resource: unknown
    install.operator.istio.io/owning-resource-namespace: istio-system
    istio.io/rev: default
    operator.istio.io/component: Pilot
    operator.istio.io/managed: Reconcile
    operator.istio.io/version: 1.26.2
    release: istio
  name: istio
  namespace: istio-system
  resourceVersion: '11555185260'


```

![image.png](https://image.hyly.net/i/2026/08/20/88e58e102a3748783895ecfdf28024dd-0.webp)

### 各子系统数据权限实现方式

在 Java 生态中，最主流、最优雅的做法是使用 **MyBatis 的拦截器（Interceptor） + 自定义注解（Annotation） + SQL 改写** 来实现。

以下是完整的文字说明和核心代码示例：

#### 总体设计思路

1. **定义规则**：定义一个枚举，描述数据权限的种类（全部可见、本部门可见、仅本人可见等）。

2. **网关透传**：`extauthz` 鉴权通过后，根据用户的角色，推导出一个“数据权限标识（DataScope）”，并将其通过 HTTP Header 传给子系统（如：`X-Data-Scope: DEPT`，`X-Dept-Id: 100`，`X-User-Id: 1001`）。

3. **子系统上下文**：子系统利用 Spring 的 `HandlerInterceptor`（或者 Filter）拦截请求，将这些 Header 存入 `ThreadLocal` 中，以便当前线程随时读取。

4. **注解标记**：开发人员在需要控制数据权限的 Mapper 接口（或 Service 方法）上，打上 `@DataScope` 注解。

5. **MyBatis 拦截器**：拦截 MyBatis 的 `StatementHandler` (或 `Executor`) 执行 `prepare` 阶段。如果发现执行的方法上有 `@DataScope` 注解，就从 `ThreadLocal` 拿出当前用户的部门/ID，然后利用 SQL 解析工具（如 JSqlParser），自动在原始 SQL 后面追加 `WHERE` 条件，从而实现数据隔离。

#### 代码示例：MyBatis 数据权限拦截器

以下是一个简化版、但五脏俱全的核心代码示例。

##### 定义数据权限注解 `@DataScope`

在需要做数据隔离的查询方法上打这个注解，告诉拦截器该表对应的别名。

```Java
import java.lang.annotation.*;

@Target({ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface DataScope {
    /**
     * 部门表的别名 (例如在 SELECT * FROM sys_order o 中，这里填 "o")
     */
    String deptAlias() default "";

    /**
     * 用户表的别名 (如果表里存的是 creator_id)
     */
    String userAlias() default "";
}
```

##### 定义存放当前用户信息的上下文工具类

通过拦截 HTTP 请求，把 Header 里的网关透传信息存到当前线程里。

```Java
public class SecurityContextHolder {
    private static final ThreadLocal<UserInfo> CONTEXT = new ThreadLocal<>();

    public static void setUserInfo(UserInfo userInfo) {
        CONTEXT.set(userInfo);
    }

    public static UserInfo getUserInfo() {
        return CONTEXT.get();
    }

    public static void clear() {
        CONTEXT.remove();
    }

    // 内部类模拟当前用户信息
    public static class UserInfo {
        private String userId;
        private String deptId;
        private String dataScopeType; // 例如: "ALL", "DEPT", "SELF"
        // getters and setters...
    }
}
```

##### 核心：MyBatis 拦截器实现 SQL 改写

我们需要拦截 `StatementHandler` 的 `prepare` 方法。在它把 SQL 交给数据库执行前，把权限条件拼装进去。这里为了演示清晰，使用简单的字符串拼接，生产环境中强烈建议使用 `JSqlParser` 库进行安全的抽象语法树（AST）修改。

```Java
import org.apache.ibatis.executor.statement.StatementHandler;
import org.apache.ibatis.mapping.BoundSql;
import org.apache.ibatis.mapping.MappedStatement;
import org.apache.ibatis.plugin.*;
import org.apache.ibatis.reflection.MetaObject;
import org.apache.ibatis.reflection.SystemMetaObject;
import org.springframework.stereotype.Component;

import java.sql.Connection;
import java.util.Properties;

@Intercepts({
    @Signature(type = StatementHandler.class, method = "prepare", args = {Connection.class, Integer.class})
})
@Component
public class DataScopeInterceptor implements Interceptor {

    @Override
    public Object intercept(Invocation invocation) throws Throwable {
        StatementHandler statementHandler = (StatementHandler) invocation.getTarget();
        
        // 使用 MyBatis 提供的反射工具获取底层对象
        MetaObject metaObject = SystemMetaObject.forObject(statementHandler);
        
        // 先判断是不是 SELECT 语句，数据权限一般只拦截查询
        MappedStatement mappedStatement = (MappedStatement) metaObject.getValue("delegate.mappedStatement");
        if (!mappedStatement.getSqlCommandType().name().equals("SELECT")) {
            return invocation.proceed(); // 不是查询，直接放行
        }

        // 获取方法上的 @DataScope 注解 (需要结合代理找到原始方法，此处简化处理)
        DataScope dataScope = getAnnotation(mappedStatement);
        if (dataScope == null) {
            return invocation.proceed(); // 没打注解，说明不需要控制数据权限
        }

        // 获取当前请求的用户信息 (从 ThreadLocal 里拿)
        SecurityContextHolder.UserInfo userInfo = SecurityContextHolder.getUserInfo();
        if (userInfo == null) {
            return invocation.proceed();
        }

        // 如果是超级管理员，直接放行 (ALL 级别)
        if ("ALL".equals(userInfo.getDataScopeType())) {
            return invocation.proceed();
        }

        // 核心：取出原始 SQL，并拼接权限条件
        BoundSql boundSql = statementHandler.getBoundSql();
        String originalSql = boundSql.getSql();
        String appendSql = buildDataScopeSql(dataScope, userInfo);

        if (appendSql != null && !appendSql.isEmpty()) {
            // 简单组装：将原 SQL 包装为一个子查询，再在外层拼条件
            // (生产环境建议用 JSqlParser 修改原 SQL 的 WHERE 树)
            String modifiedSql = "SELECT * FROM (" + originalSql + ") AS data_scope_wrapper WHERE " + appendSql;
            
            // 将改写后的 SQL 重新塞回去
            metaObject.setValue("delegate.boundSql.sql", modifiedSql);
        }

        // 继续执行 MyBatis 流程
        return invocation.proceed();
    }

    /**
     * 根据数据权限类型，组装 SQL 条件
     */
    private String buildDataScopeSql(DataScope dataScope, SecurityContextHolder.UserInfo userInfo) {
        StringBuilder sqlBuilder = new StringBuilder();
        String deptAlias = dataScope.deptAlias().isEmpty() ? "" : dataScope.deptAlias() + ".";
        String userAlias = dataScope.userAlias().isEmpty() ? "" : dataScope.userAlias() + ".";

        switch (userInfo.getDataScopeType()) {
            case "DEPT":
                // 本部门可见
                sqlBuilder.append(deptAlias).append("dept_id = '").append(userInfo.getDeptId()).append("'");
                break;
            case "DEPT_AND_CHILD":
                // 本部门及下属部门可见 (通常通过 like 匹配层级树，或者 IN 子查询)
                // 这里假设通过部门树编码进行 like
                sqlBuilder.append(deptAlias).append("dept_id IN (SELECT dept_id FROM sys_dept WHERE parent_id = '").append(userInfo.getDeptId()).append("')");
                break;
            case "SELF":
                // 仅本人可见
                sqlBuilder.append(userAlias).append("creator_id = '").append(userInfo.getUserId()).append("'");
                break;
            default:
                // 默认阻断或抛异常
                sqlBuilder.append("1 = 0");
        }
        return sqlBuilder.toString();
    }

    @Override
    public Object plugin(Object target) {
        return Plugin.wrap(target, this);
    }

    @Override
    public void setProperties(Properties properties) {
    }

    // 这是一个模拟方法，实际开发中需要通过反射获取 Mapper 方法上的注解
    private DataScope getAnnotation(MappedStatement mappedStatement) {
        // 实现逻辑略：通过 mappedStatement.getId() 获取类名和方法名，然后利用反射获取 @DataScope
        return null; 
    }
}
```

##### 在业务代码中使用

经过上述配置后，业务子系统的开发人员只需要做非常简单的事。

**Mapper 接口：**

```Java
@Mapper
public interface OrderMapper {

    // 告诉拦截器，这句 SQL 中订单表的别名是 "o"
    @DataScope(deptAlias = "o", userAlias = "o")
    @Select("SELECT * FROM sys_order o WHERE o.status = 1")
    List<Order> selectOrderList();
}
```

**发生了什么？**

- 当一个部门 ID 为 `10` 的销售主管（被配置为“本部门可见”）调用该方法时。

- 他期望执行的是：`SELECT * FROM sys_order o WHERE o.status = 1`。

- 但底层的 MyBatis 拦截器瞬间把 SQL 替换成了：`SELECT * FROM (SELECT * FROM sys_order o WHERE o.status = 1) AS data_scope_wrapper WHERE o.dept_id = '10'`。

- 从而优雅地实现了数据权限隔离。

### RBAC和ABAC详解

在权限体系设计中，RBAC 和 ABAC 是两种最核心的模型。它们的根本区别在于**判断权限的依据不同**。

#### RBAC (基于角色的访问控制)

- **核心逻辑**：Who you are。权限赋予“角色”，用户通过绑定“角色”来获取权限。

- **模型链条**：用户 (User) -\> 角色 (Role) -\> 权限标识 (Permission)。

- **适用场景**：静态的、层级分明的业务系统（如后台管理、CRM、ERP）。例如：“财务经理可以查看所有账单”。

#### ABAC (基于属性的访问控制)

- **核心逻辑**：What you have + Context。根据用户的属性、资源的属性以及环境上下文，通过“规则引擎”动态计算是否放行。

- **判断维度**：

    - **主体属性 (User)**：职位、部门、安全许可级别。

    - **客体属性 (Resource)**：文档机密等级、创建者、所属项目。

    - **环境属性 (Environment)**：当前时间、IP 段、设备类型（公司电脑还是个人手机）。

- **适用场景**：动态的、细粒度极高的安全场景（如 AWS IAM、金融核心数据访问）。例如：“仅允许研发部员工在工作日 9:00-18:00，通过公司内网 IP，修改机密级别为‘内部’且属于他们自己参与的项目的文档”。

**对比总结：**

| 对比维度 | RBAC | ABAC |
| --- | --- | --- |
| **控制粒度** | 粗粒度（通常到菜单、按钮、API 级别） | 极细粒度（可控制到单条数据、特定时间段） |
| **设计复杂度** | 较低（建好角色表分配即可） | 极高（需要引入规则引擎，编写大量的判断策略） |
| **性能** | 高（基于数据库或 Redis 简单的关系映射查询） | 较低（每次请求都需要动态计算多维度策略规则） |
| **日常维护** | 需要管理员手动去调整用户的角色关联 | 规则设定好后自动化运转，但修改规则门槛高 |

#### ABAC 能做，但 RBAC 绝对做不到的场景（RBAC 的死穴）

RBAC 的致命弱点在于它是一个**静态模型**。它只关心“你是谁（角色）”，完全不关心“当前环境是什么”、“资源属于谁”。如果强行用 RBAC 解决动态问题，会导致**角色爆炸（Role Explosion）**。

##### 场景 1：基于上下文（环境）的动态风控

- **需求**：“财务人员只有在工作日 9:00-18:00，且连接公司内网 IP 时，才能发起 100 万以上的转账操作。在家办公或周末只能查看，不能转账。”

- **RBAC 的表现**：做不到。RBAC 的角色分配是静态的。只要你拥有“财务”角色，你半夜两点在网吧也能转账。

- **ABAC 的表现**：轻松拿捏。ABAC 的策略引擎可以动态读取 `User.Role = 财务` AND `Env.Time = 09:00-18:00` AND `Env.IP = 内网段`，只有全部通过才放行。

##### 场景 2：基于主客体关联的细粒度数据隔离

- **需求**：“在医院系统中，主治医生可以查看病历，但**只能查看自己当前负责的病人的病历**。”

- **RBAC 的表现**：崩溃。为了实现这个，你需要为每一个病人建一个角色（例如：`张三的医生角色`、`李四的医生角色`），如果有 10 万个病人，就要建 10 万个角色，系统直接瘫痪。

- **ABAC 的表现**：完美契合。只需要一条策略：`Allow` IF `User.Type = 医生` AND `User.ID == Resource(病人病历).AttendingDoctorID`。

##### 场景 3：基于资源属性（涉密等级）的访问控制

- **需求**：“研发部员工默认只能访问‘内部公开’级别的文档；如果要访问‘机密’级别文档，员工的安全许可级别（Clearance Level）必须大于等于文档的机密级别。”

- **RBAC 的表现**：极其繁琐。需要建立“研发-普通角色”、“研发-机密角色1”、“研发-机密角色2”，并且每次文档密级调整，都要去动用户的角色。

- **ABAC 的表现**：动态计算。对比属性 `User.ClearanceLevel >= Resource.SecretLevel` 即可。

#### RBAC 能做，但 ABAC 做不到（或做得极差）的场景

虽然理论上 ABAC 可以把“角色”当作一个属性（从而包容 RBAC），但在实际工程管理中，**ABAC 在“确定性审计”和“宏观管理”上是一场噩梦**。

##### 场景 1：全局权限审计（上帝视角）

- **需求**：公司合规部门来审计，要求导出：“**‘财务总监’这个岗位，在全公司系统里到底能点开哪些菜单？调用哪些接口？**”

- **RBAC 的表现**：一秒查出。因为关系是静态入库的（角色 -\> 菜单/接口），直接写个 SQL 联表查询就能拉出一份清晰的清单。

- **ABAC 的表现**：**数学上几乎无法回答**。因为 ABAC 没有静态绑定的概念，它的权限是运行时动态计算的。要回答“财务总监能看什么”，你必须把全公司几亿条数据遍历一遍，模拟财务总监去访问，看看规则引擎返回 True 还是 False。合规审计在纯 ABAC 系统面前往往会抓狂。

##### 场景 2：员工入职/调岗的高效分配

- **需求**：“新来了一个叫李四的实习生，分配到华南大区销售部。”

- **RBAC 的表现**：极其简单。管理员在后台把李四拖进“华南区销售实习生”的角色组，李四瞬间获得了所有该有的基础菜单和按钮权限。前端也能立刻根据角色渲染出他该看的页面。

- **ABAC 的表现**：管理门槛极高。由于没有“角色组”打包权限的概念，管理员必须确保李四的用户画像里被打上了完美的属性标签（地区=华南，部门=销售，职级=实习生）。如果系统依赖某个非常偏门的属性（比如“所在办公楼层”），一旦标签填漏了，李四就无法正常工作。

##### 场景 3：前端菜单树的快速渲染

- **需求**：用户登录后，前端需要立刻知道左侧 100 个菜单中，哪 20 个该显示出来。

- **RBAC 的表现**：登录时带回一个 Code 列表 `["menu:order", "menu:user"]`，前端瞬间渲染完毕。

- **ABAC 的表现**：前端无法在登录时拿到确切的菜单列表。因为在 ABAC 逻辑里，你能不能看“订单菜单”，可能取决于当前是几点，或者这个菜单里目前有没有你的数据。这会导致前端渲染逻辑极其难以设计。

#### 总结：各自的边界与业界最佳实践

| 维度 | RBAC 的边界（适合做什么） | ABAC 的边界（适合做什么） |
| --- | --- | --- |
| **防御重点** | **功能权限**（能不能进这个页面，能不能点这个按钮） | **数据权限 / 环境风控**（能看哪条具体的数据，能不能在这个时间/地点操作） |
| **管理体验** | 对系统管理员极其友好，适合做产品化的后台管理页面。 | 对安全合规专家友好，对日常运营人员是灾难，难以做成直观的 UI 配置。 |
| **性能** | 极快（通常是基于 Redis 的简单匹配）。 | 较慢（需要解析规则表达式，甚至要临时查库拉取资源属性）。 |

**真正的最佳实践：RBAC 与 ABAC 的混合架构（RBAC + ABAC）**

在类似于 Kubernetes + Istio 这样的大型微服务集群中，现代零信任架构通常这样设计：

1. **外层用 RBAC 挡住 90% 的无效请求**： 前端菜单显示、按钮展示、Istio 网关 (`extauthz`) 拦截，**全部使用 RBAC**。只要用户没有“订单删除”的角色，网关直接拦截。这保证了系统的高性能和易管性。

2. **内层用 ABAC 做最后 10% 的精准收口**： 当请求过了网关，到达 `OrderService` (订单微服务) 内部时。微服务在执行 SQL 删除前，调用本地的 ABAC 规则引擎（如 Open Policy Agent - OPA），判断：“当前时间是否允许？这条订单是不是这个操作人创建的？”满足条件才最终落库。



> **总结：调研各产品线，RBAC已经满足需求，目前没有ABAC的使用场景，故先开发RBAC，以后有实际ABAC场景需求再对各子系统开发极细粒度权限（有状态的ABAC只能在子系统上做）。**
> 
> 



### 基于 ExtAuthz 的统一 RBAC 权限中心设计与各系统接入规范

为了彻底剥离 Keycloak 的沉重依赖并统一纳管各业务线权限，本规范定义了以自研 **`micro-extauthz`** 为核心的统一权限服务。该服务基于云原生 Istio Gateway 架构，统一管控领域（Realm）、客户端（Client）、用户（User）、角色（Role）、菜单（Menu）、按钮（Button）、权限字符（PermCode）、URL（API）八大核心要素，并提供标准化的子系统接入生命周期管理。

#### 核心概念与数据模型设计

权限中心将粗粒度的租户/客户端隔离与细粒度的展示层（菜单/按钮）、网关层（API URL）权限整合为统一的模型。

##### 实体拓扑关系图

```mermaid
flowchart TD
    Realm["领域 Realm/Tenant<br/>(顶层租户/域隔离，如: 停车域、充电商户域)"]
    Client["客户端 Client/App<br/>(具体应用端，如: acp-admin-web, acc-app-api)"]
    Role["角色 Role"]
    Perm["资源/权限 Permission"]
    User["用户 User"]
    Menu["类型: MENU<br/>(前端路由与页面)"]
    Button["类型: BUTTON<br/>(界面操作按钮)"]
    Api["类型: API<br/>(网关鉴权规则: Method + Path)"]

    Realm -->|"1:N"| Client
    Client -->|"1:N"| Role
    Client -->|"1:N"| Perm
    User -->|"多对多 (User_Role)"| Role
    Role -->|"绑定 (Role_Permission)"| Perm
    Perm --> Menu
    Perm --> Button
    Perm --> Api
```

##### 核心数据表结构规范 (DDL)

```SQL
-- 1. 领域表 (顶级租户/域隔离)
CREATE TABLE iam_realm (
    realm_id        VARCHAR(32) PRIMARY KEY,     -- 领域编码，如 "tenant_acp", "tenant_acc"
    realm_name      VARCHAR(64) NOT NULL,        -- 领域名称
    status          TINYINT DEFAULT 1,           -- 1:启用, 0:停用
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 2. 客户端登记表 (支持人机与跨端交互)
CREATE TABLE iam_client (
    client_id       VARCHAR(64) PRIMARY KEY,     -- 接入端ID，如 "acp-parking-web", "order-m2m-service"
    realm_id        VARCHAR(32) NOT NULL,        -- 所属领域
    client_name     VARCHAR(64) NOT NULL,        -- 客户端名称
    client_secret   VARCHAR(128) NOT NULL,       -- 客户端通信密钥 (BCrypt加密)
    client_type     VARCHAR(20) DEFAULT 'CONFIDENTIAL', -- PUBLIC (前端SPA), CONFIDENTIAL (后端服务)
    redirect_uris   VARCHAR(512),                -- 允许的登录回调URL (逗号分隔)
    token_ttl_sec   INT DEFAULT 7200,            -- Access Token 存活时长 (秒)
    is_first_party  TINYINT DEFAULT 1,           -- 1:第一方系统(免授权弹窗), 0:第三方系统
    status          TINYINT DEFAULT 1,
    KEY idx_realm (realm_id)
);

-- 3. 统一资源与权限表 (菜单、按钮、URL归一化)
CREATE TABLE iam_permission (
    perm_id         BIGINT AUTO_INCREMENT PRIMARY KEY,
    client_id       VARCHAR(64) NOT NULL,        -- 资源归属客户端
    parent_id       BIGINT DEFAULT 0,            -- 父级权限ID (支持多级菜单树与树状归属)
    perm_type       VARCHAR(20) NOT NULL,        -- 'MENU'(菜单), 'BUTTON'(按钮), 'API'(纯后端接口)
    name            VARCHAR(64) NOT NULL,        -- 权限名称 (如: "车辆出入场", "新增车位")
    perm_code       VARCHAR(100),                -- 前端权限标识符 (如: "park:berth:add")
    route_path      VARCHAR(255),                -- 前端路由路径 (MENU类型专用，如: "/park/berth")
    component       VARCHAR(255),                -- 前端组件路径 (如: "views/park/berth/index")
    icon            VARCHAR(64),                 -- 菜单图标
    api_method      VARCHAR(10),                 -- HTTP方法 (ALL, GET, POST, PUT, DELETE)
    api_path        VARCHAR(255),                -- 后端请求路径模式 (如: "/api/v1/berth/**")
    sort_order      INT DEFAULT 0,               -- 排序值
    status          TINYINT DEFAULT 1,
    KEY idx_client (client_id),
    KEY idx_perm_code (perm_code),
    KEY idx_api (api_method, api_path)
);

-- 4. 角色表
CREATE TABLE iam_role (
    role_id         VARCHAR(64) PRIMARY KEY,     -- 如: "role_acp_admin"
    client_id       VARCHAR(64) NOT NULL,        -- 关联所属应用客户端
    role_name       VARCHAR(64) NOT NULL,
    data_scope      VARCHAR(20) DEFAULT 'SELF',  -- 数据权限类型: ALL, DEPT, DEPT_AND_CHILD, SELF
    status          TINYINT DEFAULT 1,
    KEY idx_client (client_id)
);

-- 5. 角色-权限关联表 (多对多)
CREATE TABLE iam_role_permission (
    role_id         VARCHAR(64) NOT NULL,
    perm_id         BIGINT NOT NULL,
    PRIMARY KEY (role_id, perm_id)
);

-- 6. 用户-角色关联表 (多对多)
CREATE TABLE iam_user_role (
    user_id         VARCHAR(64) NOT NULL,
    role_id         VARCHAR(64) NOT NULL,
    PRIMARY KEY (user_id, role_id)
);
```

##### 权限字符（PermCode）与 URL 绑定规范

- **格式要求**：采用冒号分隔的标准三段式：`[系统/端标识]:[模块]:[操作]`。

    - 系统标识必须与客户端业务域呼应（如停车 `park`、充电 `charge`、系统管理 `sys`）。

    - 常规操作动作：`add`（新增）、`delete`（删除）、`update`（修改）、`query`（查询）、`export`（导出）、`import`（导入）。

    - *示例*：`park:berth:add`、`park:order:export`。

- **多对多映射机制**：

    - 一个前端按钮（`BUTTON`）可挂载多个后端 `API`（例如一个“导出”按钮可能同时请求 `/export/task` 创建任务及 `/export/download` 下载文件）。

    - 一个公共 `API` 可绑定到多个 `BUTTON` 或直连挂载。

    - `micro-extauthz` 引擎在授权时，会将用户拥有的角色所包含的全部 `perm_type IN ('BUTTON', 'API')` 展开，提取其中的 `(api_method, api_path)` 注入到鉴权索引表中。

#### 网关 ExtAuthz 鉴权与运行机制

流量进入集群统一网关（Istio IngressGateway）后，Envoy 外部鉴权过滤器对请求进行拦截处理，具体流程如下：

```mermaid
flowchart TD
    A["HTTP 请求"] --> B["Istio IngressGateway"]
    B -->|"Envoy ext_authz HTTP Check"| C["micro-extauthz 引擎<br/>1. 校验 Authorization Token<br/>2. 提取 (client_id, user_id, roles)<br/>3. 匹配 Redis: 当前角色是否有权调用 (Method + Path)"]
    C -->|"鉴权失败 / 校验不合法"| D["返回 401 或 403<br/>(拦截流量，不进内网)"]
    C -->|"鉴权通过 (200 OK)"| E["向后注入 Headers:<br/>- X-User-Id: 1001<br/>- X-Client-Id: acp-web<br/>- X-Data-Scope: DEPT<br/>- X-Dept-Id: 10"]
    E --> F["下游业务微服务集群"]
```

#### Redis 缓存组织架构（亚毫秒级校验核心）

~~`micro-extauthz` 坚决不在处理网关流量时直查关系型数据库，所有规则均由数据同步机制（Canal 监听或业务后台发布订阅广播）加载至 Redis 内存模型中：~~

可以第一次查询数据库，之后把相关数据放到redis里去。

| Redis Key 设计 | 数据结构 | 作用与内容 |
| --- | --- | --- |
| `iam:token:{token_value}` | String (JSON) | 缓存会话信息: `{ "user_id": "1001", "client_id": "acp-web", "roles": ["r_admin"], "dept_id": "10" }` |
| `iam:client:{client_id}:roles:{role_id}:apis` | Set | 存储该角色被允许的所有 API 表达式集合，形如 `POST:/api/v1/berth/*`、`GET:/api/v1/order/**` |
| `iam:client:{client_id}:public_apis` | Set | 存储该客户端的白名单接口（免鉴权直放路径） |
| `iam:client:{client_id}:m2m_whitelist` | Set | M2M 机器凭据专属的 API 权限规则集 |

### 第三方及各子系统接入全流程规范

各业务系统（如充电 ACC、停车 ACP、第三方合作商系统）接入统一权限中心，需依次完成以下六个标准化步骤。

#### 步骤一：客户端申请与入驻

接入前，由子系统负责人向 IAM 运维团队提交入驻申请表：

- **申请内容**：

    1. **应用类型**：Web SPA（前端单页应用）、移动端 App、或纯服务间调用的 M2M 模块。

    2. **所属领域**：明确所属 Realm（默认归入通用业务 Realm）。

    3. **系统回调地址（Redirect URIs）**：前端登录完成后的跳转回调 URL。

- **下发凭证**：

    - `client_id`：如 `acp-parking-system`

    - `client_secret`：如 `sec_98f7e2a4...`

#### 步骤二：权限元数据整理与上报

子系统必须在发布上线前，将其系统内的菜单、按钮、URL 按照统一格式上报。

##### 元数据上报格式（JSON 模板）

```JSON
{
  "client_id": "acp-parking-system",
  "resources": [
    {
      "name": "泊位管理",
      "perm_type": "MENU",
      "perm_code": "park:berth:view",
      "route_path": "/park/berth",
      "component": "park/berth/index",
      "children": [
        {
          "name": "新增泊位",
          "perm_type": "BUTTON",
          "perm_code": "park:berth:add",
          "apis": [
            { "method": "POST", "path": "/berth/add" },
            { "method": "POST", "path": "/berth/import" }
          ]
        },
        {
          "name": "泊位上线/下线",
          "perm_type": "BUTTON",
          "perm_code": "park:berth:online",
          "apis": [
            { "method": "POST", "path": "/berth/berthOnline" }
          ]
        }
      ]
    }
  ]
}
```

> **注意**：后期各子系统如需对菜单、按钮进行改动，直接在 IAM 统一管理后台的“资源管理”和“角色授权”页面配置，**无需二次开发或重新发版微服务**。
> 
> 

#### 步骤三：网关接入配置（集群运维团队操作）

业务微服务部署到 Kubernetes 集群后，配置 Istio 统一入口：

##### VirtualService 暴露外部路由

```YAML
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: vs-acp-parking
  namespace: acb-standard-prod
spec:
  hosts:
    - "api.parking.yourdomain.com"
  gateways:
    - istio-system/cluster-unified-gateway
  http:
    - match:
        - uri:
            prefix: /berth/
      route:
        - destination:
            host: acp-parking-service.acb-standard-prod.svc.cluster.local
            port:
              number: 8080
```

##### AuthorizationPolicy 拦截纳管

网关统一在 `istio-system` 下对指定域名和敏感路径开启鉴权保护：

```YAML
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: authz-acp-parking
  namespace: istio-system
spec:
  selector:
    matchLabels:
      istio: ingressgateway
  action: CUSTOM
  provider:
    name: micro-extauthz
  rules:
    - to:
        - operation:
            paths:
              - "/berth/*"
              - "/parkEoc/*"
      when:
        - key: request.headers[host]
          values: ["api.parking.yourdomain.com"]
```

#### 步骤四：前端系统接入规范（Web / SPA）

前端系统不需要自行实现复杂的权限计算逻辑，遵循“拉取权限树 -\> 路由动态注册 -\> 按钮指令控制”的极简流程。

##### 登录与凭据存储

- 用户登录成功后，前端获取并持有包含 `client_id` 信息的 Access Token。

- 后续所有 HTTP 请求均在 Header 中追加：`Authorization: Bearer <token>`。

##### 动态路由守卫逻辑（Vue Router 示例）

```JavaScript
// router/permission.js
router.beforeEach(async (to, from, next) => {
  const token = getToken();
  if (!token) {
    window.location.href = `/login?redirect=${encodeURIComponent(to.fullPath)}`;
    return;
  }

  // 若尚未加载用户权限元数据
  if (!store.getters.hasPermissionLoaded) {
    try {
      // 1. 调用统一 IAM 接口拉取当前客户端分配给该用户的权限
      const { menuTree, permissions } = await http.get('/api/iam/user/permissions', {
        headers: { 'X-Client-Id': 'acp-parking-system' }
      });

      // 2. 将 permissions (如 ['park:berth:add']) 存入 Vuex/Pinia 供指令使用
      store.commit('SET_PERMISSIONS', permissions);

      // 3. 将 menuTree 解析为 Vue 路由对象，执行动态挂载
      const dynamicRoutes = generateRoutesFromMenu(menuTree);
      dynamicRoutes.forEach(route => router.addRoute(route));
      store.commit('SET_PERMISSION_LOADED', true);

      next({ ...to, replace: true });
    } catch (err) {
      next('/403');
    }
  } else {
    next();
  }
});
```

##### 按钮级权限控制（前端防呆指令）

在按钮上使用自定义指令 `v-hasPermi`。如果当前用户没有对应的权限字符，DOM 元素将被自动移除：

```HTML
<template>
  <!-- 只有具备 park:berth:add 权限字符的用户才可看到此按钮 -->
  <el-button 
    v-hasPermi="['park:berth:add']" 
    type="primary" 
    @click="handleAdd">
    新增泊位
  </el-button>
</template>
```

#### 步骤五：后端微服务接入规范（零鉴权侵入）

后端微服务完全不需要集成 Spring Security、Apache Shiro 或各类复杂的认证拦截器，只需专注业务与数据权限。

##### 移除功能性鉴权代码

- 移除所有 Controller 层的权限检查注解（如 `@PreAuthorize`）。

- 将原有的登录校验 Filter、Token 解析代码彻底清理。

##### 提取网关透传的上下文 Headers

网关 `micro-extauthz` 验证合法后，会将用户信息和数据权限标识以标准 Header 透传给下游。后端只需通过 Filter 提取并保存在上下文对象中：

| 透传 Header 字段 | 说明 | 示例 |
| --- | --- | --- |
| `X-User-Id` | 统一用户唯一主键 | `1001` |
| `X-Username` | 当前登录账号名 | `zhangsan` |
| `X-Client-Id` | 发起请求的客户端标识 | `acp-parking-system` |
| `X-Data-Scope` | 数据权限范围类型 | `ALL, DEPT, DEPT_AND_CHILD, SELF` |
| `X-Dept-Id` | 用户归属部门编码 | `10024` |

##### 保留并适配数据权限

后端子系统继续保留文档前述的 **MyBatis 数据权限拦截器（`DataScopeInterceptor`）**，直接读取上述 Header 中的 `X-Data-Scope` 与 `X-Dept-Id`，在 SQL 层执行 `WHERE dept_id = ...` 的拼接改写。

#### 步骤六：机器对机器（M2M）纯接口调用规范

针对没有前端用户界面的纯后端系统调用（如：数据中台定时抽取车位状态）：

1. **凭据获取**：第三方系统通过 Client Credentials 流程，携带 `client_id` 与 `client_secret` 请求 IAM 获取机器 Token：

```HTTP
POST /oauth2/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=partner-sync-app&client_secret=sec_xxxx
```

2. **调用业务接口**：带着换取的 Token 请求 Istio Gateway：

```HTTP
GET /berth/berthOnline HTTP/1.1
Host: api.parking.yourdomain.com
Authorization: Bearer <m2m_token>
```

3. **网关透传**：`micro-extauthz` 识别到该 Token 为机器凭证后，只匹配该客户端在后台分配的白名单 API。放行时不会传递 `X-User-Id`，而是传递：

```HTTP
X-Client-Id: partner-sync-app
X-Auth-Type: M2M
```

### 接口规范与错误响应标准

#### 核心端点列表

| 端点路径 | 请求方法 | 描述 |
| --- | --- | --- |
| `/api/iam/v1/auth/login` | POST | 用户名/密码/客户端ID 登录，返回 JWT Access Token |
| `/api/iam/v1/auth/logout` | POST | 退出登录，注销当前会话并同步至 Redis 黑名单 |
| `/api/iam/v1/user/permissions` | GET | 传入 Token 与 `X-Client-Id`，获取前端所需的菜单树与按钮权限字符列表 |
| `/oauth2/token` | POST | 标准 OAuth2 换票接口（支持 `authorization_code`、`client_credentials`） |
| `/auth/verify` | GET/POST | **Envoy 专用内部回调端点**，供 Istio 网关调用执行放行决策 |

#### 网关标准拦截响应码

当请求无法通过 `micro-extauthz` 鉴权时，网关将在边缘层直接切断连接并向调用方返回结构化 JSON：

- **401 Unauthorized（未提供凭证 / 凭证已过期失效）**：

```JSON
{
  "code": 40101,
  "message": "凭证已过期或无效，请重新登录",
  "data": null
}
```

- **403 Forbidden（无权访问目标接口 / 客户端越权）**：

```JSON
{
  "code": 40301,
  "message": "操作失败：您没有访问该资源的权限 [park:berth:add]",
  "data": null
}
```

通过以上方案，各子系统只需完成 **“提报 Client”**、**“按格式登记菜单/按钮/URL”**、并在前端配置 **“路由守卫”**，即可在 1 天内完成中心化安全纳管，微服务后端实现完全零鉴权代码侵入。

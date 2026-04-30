# `did:proof` 方法规范

Version 1.0.0

## 文档状态

本文档规定了 `did:proof` DID 方法。该方法面向 PaperProof 发布与验证生态设计，应与 [W3C DID Core Recommendation](https://www.w3.org/TR/did-core/) 结合阅读。

本规范将 PROOF 定义为一种面向 PaperProof 生态的 DID **方法**。本文保留 `did:proof` 标识符命名空间、编码选择和生成规则，并围绕 PaperProof 的核心场景定义该方法：**可验证发布工件**及其**受治理的版本生命周期**。

本文档最新版本可在 [PaperProofLabs/proof 仓库](https://github.com/PaperProofLabs/proof/blob/main/doc/en/Proof%20Protocol%20Specification.md) 获取。

## 1. 引言

`did:proof` 是一种面向**可验证发布工件**的去中心化标识符方法，尤其适用于其最终发布形态需要长期保持可识别、可检索、可验证的学术工件、文档工件与其他数字发布对象。

与通常优先标识人、组织、钱包或设备控制主体的通用 DID 方法不同，`did:proof` 优先面向**工件中心（artifact-centric）身份**。在 PaperProof 系统中，DID 主体通常是：

- 一个发布记录，
- 一个规范意义上的最终发布工件，
- 一个受治理的发布实体，
- 或一个带版本语义的学术对象。

因此，该方法不仅支持主体控制关系，还原生支持：

- 规范最终工件绑定，
- 可治理的发布状态，
- 追加式版本链，
- 去中心化存储引用，
- 以及第三方对已检索工件的后验验证。

这些要求在 `did:proof` 中是**方法级要求**，而不是可选的应用约定。

## 2. 设计目标

`did:proof` 方法旨在满足以下目标：

1. 以去中心化且全局唯一的方式标识发布工件。
2. 将 DID 绑定到**最终发布工件**，而非仅绑定到未发布的本地源文件。
3. 表达预留、发布、被后续版本替代、停用等发布生命周期状态。
4. 保留追加式版本链，并使早期版本继续保持可审计性。
5. 使解析器和依赖方能够直接从 DID 解析结果中获取工件验证所需输入。
6. 支持受治理的运行方式，使发布、替代、恢复、停用等权限受到协议或治理策略约束。

## 3. 为什么需要新的 DID 方法

之所以引入 `did:proof`，是因为现有通用 DID 方法本身并不要求、也未标准化以下对 PaperProof 至关重要的语义：

1. **规范工件绑定**
   `did:proof` 要求 DID 能够绑定最终发布工件的摘要与存储定位信息。

2. **发布状态语义**
   `did:proof` 要求方法层支持面向发布的状态模型，而非仅停留在通用的 create/update/deactivate 操作。

3. **追加式版本链**
   `did:proof` 要求方法层支持后续版本发布，同时保留先前版本的可验证性。

4. **工件检索与验证输入**
   `did:proof` 要求方法层承载足以支持独立工件验证的发布与存储元数据。

5. **受治理的发布权限**
   `did:proof` 不仅表达控制公钥，也表达与发布系统相关的运行与治理语义。

如果这些性质仅停留在应用层扩展，不同实现将无法被保证以一致方式解释。因此，`did:proof` 将其上升为方法级规范。

## 4. 一致性要求

本文中的 **MUST**、**MUST NOT**、**REQUIRED**、**SHALL**、**SHALL NOT**、**SHOULD**、**SHOULD NOT**、**RECOMMENDED**、**NOT RECOMMENDED**、**MAY**、**OPTIONAL** 等关键字按照 [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) 与 [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) 的定义解释。

本规范遵循 W3C DID Core 的数据模型和术语。凡本文定义的方法扩展属性，均不得破坏 DID Core 的处理预期。

## 5. 表示形式

本规范定义的主要 DID Document 表示形式为 JSON-LD。

当 `did:proof` DID Document 以 JSON-LD 表示时：

- MUST 包含 `@context`，
- MUST 包含 `id`，
- 且 `@context` MUST 包含 `https://www.w3.org/ns/did/v1`。

实现 MAY 支持其他兼容表示形式，但必须保持 DID Core 的处理语义。

## 6. 方法名

标识该 DID 方法的名称字符串为：

```text
proof
```

使用该方法生成的 DID MUST 以前缀：

```text
did:proof
```

开头，且必须为小写。

## 7. 适用系统

`did:proof` 适用于区块链集成的发布生态，尤其是以下场景：

- 去中心化账本记录紧凑的发布事实；
- 去中心化或分布式存储保存规范最终发布工件；
- 工件会随时间演进并产生后续版本；
- 依赖方需要将已检索内容与权威发布记录进行独立比对验证。

该方法尤其适用于 PaperProof 协议，以及类似的学术文档、公共记录、证据文档、报告和其他数字发布工件场景。

## 8. `did:proof` 标识符语法

### 8.1 一般结构

`did:proof` 标识符结构沿用既有的 PROOF 标识符设计，并由本规范采纳为该 DID 方法的语法结构。

<img src="image/proof.png" alt="PROOF Structure" style="zoom: 67%;" />

特殊标识符 `did:proof:info` MAY 用于方法级信息或解析引导信息。它本身不是普通工件 DID，且 SHOULD NOT 被用作规范最终发布工件的标识符。

### 8.2 ABNF

```abnf
proof-did = "did:proof:" proof-specific-identifier
proof-specific-identifier = suffix / "info"
suffix = 22*42(ALPHA / DIGIT)
```

说明：

- `suffix` 是主要的方法特定标识后缀。

### 8.3 标识符生成

既有生成逻辑保持不变：

1. 选择密码算法，如 SM2、Ed25519 或 Secp256k1。
2. 生成公私钥对。
3. 使用 Base58、Base64 或 Base32 对公钥进行编码。
4. 将前缀 `did:proof:` 与编码后的公钥字符串拼接，形成完整 DID。

<img src="image/generateProof.png" alt="PROOF Generation" />

密码算法前缀：

| 密码算法 | 编码前缀 |
| --- | --- |
| SM2 | `z` |
| ED25519 | `e` |
| Secp256k1 | `s` |

编码方式前缀：

| 编码方式 | 编码前缀 |
| --- | --- |
| Base58 | `f` |
| Base64 | `s` |
| Base32 | `t` |

### 8.4 标识符语义

`did:proof` 标识符在 `proof` 命名空间中全局唯一。DID 字符串本身不可变；生命周期变化影响的是 DID Document 及其相关元数据，而非 DID 字符串本身。

尽管 `did:proof` 的标识符生成过程可能基于与控制者相关的密码学材料，但其方法语义仍然是工件中心的。

在 `did:proof` 方法中，DID 并不声称自己是工件字节内容的直接编码。相反，DID 所标识的是一个受治理的发布记录或工件身份锚点，而规范的最终发布工件则通过方法定义的元数据与该 DID 绑定，例如规范工件哈希、规范工件定位符、发布状态以及版本谱系。

这种区分是有意设计的。它使 `did:proof` 能够支持预留、受治理发布、追加式版本演化、恢复以及后续独立验证，而无需在每次发布新工件版本时重新生成 DID 字符串本身。

因此，`did:proof` 之所以是工件中心的，并不是因为 DID 字符串直接来源于工件内容，而是因为该方法的主要语义聚焦于已发布工件在时间维度上的标识、发布、绑定、检索与验证。

## 9. 方法特征

`did:proof` 的独特特征包括：

1. **工件中心身份**
   DID 主体通常表示发布工件或受治理的工件记录。

2. **规范最终工件绑定**
   该方法意在绑定最终发布工件，而不是绑定预发布源文件。

3. **发布状态感知**
   DID 解析结果可以暴露主体当前是仅预留、已正式发布、被后续版本替代还是已停用。

4. **追加式版本链**
   已发布版本应持续可审计，并且 SHOULD 通过带版本语义的解析保持独立可解析。

5. **面向验证的存储语义**
   DID Document 或 DID 文档元数据 MAY 暴露与后续检索和验证相关的存储引用与保留信息。

## 10. DID Document 要求

### 10.1 DID Core 基本要求

一个合规的 `did:proof` DID Document MUST 满足 DID Core 要求。特别地，在本规范定义的 JSON-LD 表示下，一个有效文档 MUST 包含：

- `@context`
- `id`

该文档 MAY 进一步包含 DID Core 标准属性，例如：

- `controller`
- `verificationMethod`
- `authentication`
- `assertionMethod`
- `keyAgreement`
- `capabilityInvocation`
- `capabilityDelegation`
- `service`
- `alsoKnownAs`

在本文定义的 JSON-LD 表示下，只有 `@context` 和 `id` 是普遍必需的。其他 DID Core 属性除非被特定 `did:proof` 部署 profile 或应用策略进一步约束，否则均为可选。

### 10.2 方法特定要求

当 DID 标识的是发布工件或发布记录时，一个合规的 `did:proof` DID Document SHOULD 额外包含名为 `proofMetadata` 的方法特定对象。

`proofMetadata` 是承载方法级发布语义的主要位置。

### 10.3 方法特定 `proofMetadata`

`proofMetadata` MAY 包含以下属性：

| 属性 | 类型 | 必要性 | 说明 |
| --- | --- | --- | --- |
| `subjectType` | string | 推荐 | 主体类型，例如 `artifact`、`publication`、`organization` 或 `controller`。 |
| `publicationState` | string | 推荐 | 发布生命周期状态。见第 12 节。 |
| `artifactType` | string | 可选 | 工件媒体类型，例如 `application/pdf`。 |
| `canonicalArtifactHash` | string | 对已发布工件推荐 | 规范最终发布工件的摘要。 |
| `canonicalArtifactHashAlgorithm` | string | 对已发布工件推荐 | 摘要算法标识，例如 `sha-256`。 |
| `canonicalArtifactLocator` | string | 对已发布工件推荐 | 规范工件的主要检索定位地址。 |
| `storageProvider` | string | 可选 | 存储后端名称，例如 `walrus`。 |
| `storageObjectId` | string | 可选 | 提供方特定的存储对象标识。 |
| `storageEndEpoch` | integer | 可选 | 若适用，存储保留截止 epoch。 |
| `versionId` | string | 对版本化工件推荐 | 当前版本标识。 |
| `previousVersion` | string | 可选 | 前一版本引用。 |
| `latestVersion` | string | 可选 | 最新已知版本引用。 |
| `reservedAt` | string | 可选 | RFC 3339 格式的预留时间戳。 |
| `publishedAt` | string | 可选 | RFC 3339 格式的发布时间戳。 |
| `governanceAuthority` | string | 可选 | 标识治理或运营权威的 DID 或 URI。 |
| `verificationPolicy` | string | 可选 | 指示依赖方如何验证该工件的策略标签。 |

### 10.4 方法特定 `attributes`

`did:proof` MAY 包含 `attributes` 数组，用于承载面向应用的描述性元数据。对于工件型 DID，这一字段尤其有用。

每个 attribute 对象 MAY 包含：

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `key` | string | 属性键。 |
| `desc` | string | 人类可读描述。 |
| `encrypt` | integer | `0` 表示明文，`1` 表示加密或受保护。 |
| `format` | string | 数据类型，例如 `text`、`image`、`video`、`mixture` 或其他应用定义类型。 |
| `value` | string | 属性值。 |

`attributes` 是面向描述性互操作的方法扩展，MUST NOT 被视为 `canonicalArtifactHash` 等规范工件绑定字段的替代。

### 10.5 验证方法

DID Document SHOULD 使用 DID Core 的 `verificationMethod`，而不是旧式 `publicKey` 属性。

支持的验证套件 MAY 包括：

- `Ed25519VerificationKey2020`
- `EcdsaSecp256k1VerificationKey2019`
- 实现定义的 SM2 验证套件

除非 DID 已被永久停用，否则文档中 SHOULD 至少存在一个被 `authentication` 或 `assertionMethod` 引用的验证方法。

### 10.6 服务

DID Document MAY 包含服务端点。对于 PaperProof 部署，常见服务包括：

- 工件检索端点，
- 发布注册端点，
- 版本查询端点，
- 或生态特定的解析服务。

如果某服务用于表示解析或检索服务，则其 SHOULD 包含：

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | 服务标识。 |
| `type` | string | 服务类型标签。 |
| `serviceEndpoint` | string 或 object | 解析或检索端点。 |
| `version` | string | 可选服务版本。 |
| `protocol` | string 或 integer | 可选传输或协议标识。 |
| `serverType` | string 或 integer | 可选部署/服务类型标识。 |
| `port` | integer | 可选端口值。 |

## 11. DID 文档元数据与 DID 解析元数据

根据 DID Core，有些信息应属于 DID document metadata 或 DID resolution metadata，而不是 DID Document 主体本身。

因此，对于 `did:proof`：

- `created` 通常 SHOULD 作为 DID 文档元数据表达；
- `updated` 通常 SHOULD 作为 DID 文档元数据表达；
- `deactivated` 在相关场景下 MUST 作为 DID 文档元数据表达；
- 解析状态、处理状态或表示层诊断信息 SHOULD 作为 DID 解析元数据表达。

因此，本规范不将 `created`、`updated` 或顶层 `proof` 对象作为普遍强制的文档内属性，尽管具体部署在需要时 MAY 包含时间戳或证明材料。

## 12. 发布状态模型

`did:proof` 引入方法特定的发布状态模型。

识别的状态包括：

- `reserved`
- `published`
- `superseded`
- `deactivated`

状态语义如下：

1. **reserved**
   标识符已存在并已被预留，但规范最终工件可能尚未绑定。

2. **published**
   DID 已绑定到规范发布工件，并具备独立验证所需的充分元数据。

3. **superseded**
   已有更新版本发布，但当前版本仍保留其历史有效性和可审计性。

4. **deactivated**
   DID 已按该方法规则停用，但停用并不意味着历史擦除。

## 13. 方法操作

`did:proof` 支持标准 DID 生命周期概念中的创建、更新与停用，但对发布工件场景做了专门化。

对于本方法，标准 DID Method 操作为：

- Create
- Read
- Update
- Deactivate

在 `did:proof` 中，Read 操作通过 DID resolution 实现。除此之外，本方法还定义了 `Append Version` 与 `Recovery` 等方法特有操作。

### 13.1 Create

Create 用于建立新的 DID 记录。

对于工件中心场景，创建操作 MAY 产生：

- 一个 `reserved` DID 记录，或
- 如果规范工件绑定已经存在，则直接产生一个 `published` DID 记录。

在创建时：

- DID MUST 唯一，
- DID Document MUST 在 `id` 字段中包含该 DID，
- 且任何所需签名或控制者授权 MUST 验证通过。

### 13.2 Read（Resolve）

对于 `did:proof` 方法，DID Method 的 Read 操作通过 DID resolution 实现。

解析操作返回 DID Document 与 DID 文档元数据。

`did:proof` 的解析器 SHOULD 能够返回足够信息，使依赖方可以：

- 判断当前发布状态，
- 判断 DID 是否指向已发布工件，
- 识别当前版本或请求版本，
- 并获取规范工件摘要、存储定位信息等验证输入。

### 13.3 Update

Update 用于在保持 DID 身份不变的前提下修改 DID 记录。

对于 `did:proof`，更新 MUST 遵循比通用 DID 更新更严格的规则：

- 如果 `publicationState` 为 `published`，则该版本的 `canonicalArtifactHash` 与 `canonicalArtifactHashAlgorithm` SHOULD 被视为不可变。
- 实现 MUST NOT 静默覆写已发布版本的规范工件绑定。
- 服务端点、治理引用、恢复密钥等运行字段 MAY 在方法治理规则约束下更新。

### 13.4 Append Version

`Append Version` 是 `did:proof` 的方法特定操作。

它用于在不使早期发布失效的前提下追加新的发布版本。

当新版本被追加时：

- 早期版本 MUST 保持历史可审计性，
- 版本链关系 SHOULD 通过 `versionId`、`previousVersion` 与 `latestVersion` 表示，
- 且早期版本 MAY 进入 `superseded` 状态，同时仍然保持可解析。

这一操作是 `did:proof` 被提出为独立方法的主要原因之一。

### 13.5 Recovery

Recovery 用于根据方法治理或恢复策略替换或恢复控制权。

Recovery 尤其适用于以下情况：

- 控制密钥丢失，
- 运营主体变更，
- 或发布治理要求受控交接。

Recovery MUST NOT 重写已针对先前版本公开发布的历史工件绑定事实。

### 13.6 Deactivate

Deactivate 用于将 DID 标记为不再处于活动状态。

对于 `did:proof`，停用：

- MUST NOT 以历史擦除为前提，
- 在法律和技术可行的情况下 SHOULD 保留过往发布事实的可验证性，
- 且 SHOULD 在 DID 文档元数据中以 `deactivated: true` 体现。

## 14. DID 解析

### 14.1 解析输出

`did:proof` 的解析器 MUST 返回与 DID Core 一致的输出。

一个合规的解析结果 SHOULD 包含：

- `didDocument`
- `didDocumentMetadata`
- `didResolutionMetadata`

### 14.2 DID 文档元数据

对于 `did:proof`，DID 文档元数据 MAY 包含：

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `created` | string | DID 创建时间。 |
| `updated` | string | 最近更新时间。 |
| `deactivated` | boolean | DID 是否已停用。 |
| `publicationState` | string | 当前发布状态。 |
| `versionId` | string | 已解析版本标识。 |
| `nextVersionId` | string | 可选的下一版本引用。 |
| `previousVersionId` | string | 可选的上一版本引用。 |
| `canonicalArtifactHash` | string | 已解析工件摘要。 |
| `canonicalArtifactHashAlgorithm` | string | 摘要算法。 |
| `canonicalArtifactLocator` | string | 工件检索定位地址。 |
| `storageProvider` | string | 存储提供方。 |
| `storageEndEpoch` | integer | 存储保留截止 epoch。 |

### 14.3 解析语义

如果 DID 标识一个发布工件，且 `publicationState` 为 `published` 或 `superseded`，则解析器 SHOULD 返回足够信息，使外部验证者可以：

1. 检索工件，
2. 计算工件摘要，
3. 将其与规范工件摘要比对，
4. 并判断已检索工件是否与权威发布记录一致。

## 15. DID Document 示例

以下示例展示了一个面向工件的 `did:proof` DID Document：

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://w3id.org/proof/v1"
  ],
  "id": "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2",
  "verificationMethod": [
    {
      "id": "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2#key-1",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2",
      "publicKeyMultibase": "z6Mkexample"
    }
  ],
  "authentication": [
    "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2#key-1"
  ],
  "assertionMethod": [
    "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2#key-1"
  ],
  "service": [
    {
      "id": "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2#artifact",
      "type": "ArtifactRetrievalService",
      "serviceEndpoint": "https://aggregator.example.org/v1/blobs/example"
    }
  ],
  "proofMetadata": {
    "subjectType": "artifact",
    "publicationState": "published",
    "artifactType": "application/pdf",
    "canonicalArtifactHash": "9b7a1b8d9d4cc2f2d6d2d24cbe5cbf8a8fa2c6f4b69f7e7275e02e4cdb6f1b11",
    "canonicalArtifactHashAlgorithm": "sha-256",
    "canonicalArtifactLocator": "https://aggregator.example.org/v1/blobs/example",
    "storageProvider": "walrus",
    "storageObjectId": "0xexample",
    "storageEndEpoch": 123456,
    "versionId": "v1",
    "publishedAt": "2026-04-29T10:00:00Z",
    "governanceAuthority": "did:proof:info"
  },
  "attributes": [
    {
      "key": "title",
      "format": "text",
      "value": "PaperProof Whitepaper"
    }
  ]
}
```

## 16. DID 方法合规说明

本规范有意与 DID Core 保持一致，并将 `did:proof` 方法聚焦于方法级语义。

特别是：

- 使用 DID Core 的 `verificationMethod`，而不是旧式的密钥描述约定；
- 不标准化传输层 HTTP 请求与响应 payload，因为 DID Core 并不要求 DID 方法定义单一传输 API；
- 在 DID Core 已经定义基础语义的地方，尽量避免重复描述对象结构；
- 按照 DID Core 的处理预期，将字段划分为必需、可选、元数据级或部署特定字段。

这种结构安排是有意而为之，并不意味着删除了一个合规 DID Document 所需的最小 DID Core 属性。

## 17. 安全考虑

### 17.1 控制密钥被攻陷

如果控制密钥被攻陷，攻击者可能尝试进行未授权更新或服务重定向。实现 SHOULD 支持恢复机制，并在适当情况下将日常认证权限与长期恢复权限分离。

### 17.2 工件替换风险

`did:proof` 的核心安全目标之一是防止工件被模糊替换。因此，已发布版本 SHOULD 暴露足以支持独立验证的规范工件摘要和检索定位地址。

### 17.3 对解析器的信任边界

解析器不应被视为唯一真相来源。依赖方 SHOULD 独立验证工件摘要，并在可能时交叉核验底层账本与存储事实。

### 17.4 版本完整性

版本更新 MUST 保持版本链完整性。解析器或运营方 MUST NOT 将新发布版本伪装成原始发布版本而不保留先前版本引用。

## 18. 隐私考虑

### 18.1 数据最小化

与工件相关的元数据 SHOULD 最小化，仅保留互操作与验证所需内容。除非确有必要，敏感个人信息 SHOULD NOT 被嵌入 DID Document。

### 18.2 公开元数据意识

由于 DID Documents 通常是公开可解析的，方法特定属性如 `attributes`、`service` 与 `governanceAuthority` SHOULD 谨慎填充。

### 18.3 加密或受保护属性

对于敏感的应用元数据，实现 MAY 采用受保护引用或加密 payload 策略，并通过 `attributes.encrypt` 字段或基于服务的访问控制模式表达其存在。

## 19. IANA 与注册表考虑

如果 `did:proof` 被提交到 W3C DID Method Registry，其注册说明 SHOULD 强调：该方法面向发布工件身份、规范最终工件绑定、可治理的发布状态以及追加式版本链。

## 20. 结论

`did:proof` 是一种面向可验证发布工件的 DID 方法，而不仅仅是一个通用区块链身份标签。它的方法级独特性体现在：

- 规范最终工件绑定，
- 发布状态语义，
- 追加式版本链，
- 去中心化检索与验证输入，
- 以及受治理的发布控制。

这些性质使该方法特别适用于 PaperProof 生态，以及其他需要让数字发布工件长期保持可识别、可检索、可验证的场景。

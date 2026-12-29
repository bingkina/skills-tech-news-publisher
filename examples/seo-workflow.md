# SEO Workflow for 51AllAI Drafts

Read this file before research and again before final validation. It controls page-level SEO for a single draft; site-wide templates, robots rules, sitemaps, schema infrastructure, publishing, and Search Console submission remain outside this draft workflow.

## 1. Build an internal SEO Brief

Search published posts and drafts before choosing the angle. Use `rg` so an empty result does not fail because of shell glob expansion.

```bash
rg -n -i "<entity>|<product>|<event keyword>" source/_posts source/_drafts
rg -n "^(title|permalink|tags|categories):" source/_posts source/_drafts
```

Record this internal brief:

```yaml
primary_entity: <official entity or product name>
event_type: <release|funding|paper|policy|product update>
primary_intent: <the main question a searcher needs answered>
secondary_intents:
  - <availability, price, comparison, usage, limits, or another supported need>
existing_related_posts:
  - <existing permalink and why it is relevant>
topic_hub: <existing topic page, if relevant>
distinct_angle: <new value supported by A-grade facts>
reader_takeaway: <读者据此可以做出的具体判断或操作，以及对应证据>
prior_coverage_action: <独立新稿、建议补更旧文或跳过，附理由>
candidate_title: <entity + action + differentiating fact>
candidate_slug: <short English slug>
```

Treat an article as a likely duplicate when it covers the same entity, event, and user intent, even if its wording differs. A new article needs a distinct factual purpose, such as a new release channel, material price change, independently verified benchmark, implementation guide, or clearly different audience. Do not manufacture an angle from B/C-grade claims.

## 2. Map evidence to user questions

For each intended section, list the user question, the answer, and its A-grade source. Remove a section when its answer cannot be supported. Favor concrete facts that help a reader decide or act:

- what changed and when;
- who can use it and in which regions or plans;
- exact entry point or setup path;
- price and a useful calculation from verified rates;
- differences from the previous version or a closely related product;
- confirmed limits that materially affect use.

The article should add editorial value beyond restating an announcement. Valid value includes a calculation using published prices, a compact comparison using verified specifications, or a plain-language explanation connecting a technical constraint to the user's choice. Label company-reported benchmarks accurately and do not turn them into independent conclusions.

### 选题与原创信息检查

先读最相关的历史报道，逐项核对原规则、本次变化、受影响的读者和实际操作。若只是延期、纠错或补充入口，且读者的问题没有变化，交付旧文路径、建议替换的段落和证据，默认不另建稿、不改正式文章。若适用人群、操作步骤或成本发生实质变化，说明新稿独立解决的问题。

按选题选用有依据的内容，不机械套用栏目。

- 版本更新或模型发布要对齐版本、日期、套餐和计量单位。比较价格时给出相同用量下的计算条件，分清输入、输出和缓存。不可直接横比不同评测条件的数字。
- 工具教程优先给出能复现的入口、步骤、预期结果与限制。只有实际完成并留有记录的操作才能称为本站实测，注明客户端版本、测试日期、账号条件和可观察结果。文档步骤、厂商演示与用户素材不能冒充亲测。国内可用性、中文支持和支付渠道分别核实。
- 连续报道写清旧规则何时结束、新旧政策能否叠加。例如同一周额度优惠延期不等于再次增加额度。用一手证据复核旧文中的关键数字，避免把过期信息写成现状。
- 交稿前指出正文中超出公告复述的具体段落，如可复算的成本、版本差异对操作的影响或已验证的限制。只有改写、扩写或换标题时回到选题阶段。不要编造体验、观点或竞争对比，也不为凑字数添加通用建议。

## 3. Write for extraction and reading

- Put the direct answer in the blockquote summary: entity, action, date or availability, and the most useful confirmed change.
- Use H2 headings that answer real questions or state concrete facts. Do not mechanically create FAQ headings.
- Keep important facts in HTML text. Do not leave essential numbers only inside a cover or chart.
- Introduce the official English name and common Chinese name naturally when both help entity recognition; do not repeat variants as keywords.
- Use a table only when it makes several comparable facts easier to scan.

## 4. Add contextual internal links

Add one to three links only when an existing article or topic page helps the reader understand the current paragraph. Link from descriptive text such as `Hy4 preview 的模型参数与 API 价格`, not `点击这里` or `更多内容`.

Prefer, in order:

1. the closest prior article needed for context;
2. a comparison or predecessor article;
3. an existing topic hub.

The site's automatic related-post block supplements these links but does not replace them. Verify every local target exists. Do not force links merely to reach a quota.

检查 source/topics/*/index.md 的 topic_tags 与新稿标签是否精确匹配。仅复用语义准确的标签。检查已发布旧文是否需要后续说明，若适用，在交付中单列旧文路径、插入位置和一句建议链接文案，标明待新稿上线后再添加。禁止让线上旧文链接到尚未发布的地址。

## 5. Prepare metadata

### Title

Use the official entity name, an action, and the most differentiating confirmed fact. Keep it concise and unique among existing titles. Avoid repeating the same keyword, boilerplate, unsupported superlatives, or a vague title that omits the entity.

### Permalink

Use `posts/YYYY/MM/<slug>/`. Keep the slug lowercase, descriptive, stable, and usually three to seven English words. Include the entity; do not encode disposable marketing wording.

### Categories and tags

Read current taxonomy every time. Choose one or two existing categories. Use two to five stable entity/product/topic tags and reuse existing spelling. Because related posts use exact shared tags, avoid one-off long-tail query phrases.

### Description

Write one or two accurate, unique sentences. Put the entity and event near the beginning, then state the concrete information the page provides. A practical editorial target is 70–120 Chinese characters, but accuracy and usefulness take precedence over length.

### Sources

Write every source used by the final article as structured frontmatter:

```yaml
sources:
  - name: <clear source title>
    url: <canonical HTTP(S) URL without credentials or tracking parameters>
    note: <short description of the facts verified>
```

Prefer canonical official pages. A source list in chat or prose is not a substitute for frontmatter. Do not create a Markdown Sources section in the body.

## 6. Validate the built draft

Run the repository's existing checks without installing new dependencies:

```bash
node --test test/*.test.mjs
npx hexo generate --draft
git diff --check
```

If the repository does not contain `test/*.test.mjs`, skip only that command and report it. Resolve the draft permalink to `public/<permalink>/index.html`, then verify:

- one descriptive title and one visible H1 represent the same article;
- meta description is present and matches the final facts;
- canonical URL equals the intended permalink;
- Open Graph title, description, URL, and image are present;
- image alt text describes the subject;
- `NewsArticle` JSON-LD parses and matches the visible title, dates, author/publisher, image, category, tags, and sources;
- `dateModified` is not fabricated by an unnecessary `updated` field;
- visible “原始来源” and JSON-LD citation contain the structured `sources`;
- internal links resolve to existing local pages;
- no duplicate title, duplicate permalink, information-gap sentence, or body Sources section remains.

验证草稿正文的链接指向已发布页面，排除仅在草稿构建中存在的目标。对已匹配专题，核对本地生成的文章与专题双向链接。若模板主动排除草稿，说明需在正式构建时复查，不修改模板。交付时简述本稿新增价值、实际验证范围和必要的旧文补更建议。没有实测时在交付说明中区分文档核对与实际操作，正文不写占位句。不承诺抓取、排名或收录结果。

Draft URLs do not need to appear in the production sitemap before publication. Sitemap, news sitemap, live HTTP status, indexing, and Search Console checks belong to a separate post-publication request.

## Avoid generic SEO additions

- Do not add `meta keywords`.
- Do not add FAQ content or `FAQPage` Schema unless the page truly needs a visible reader-facing Q&A and the site owner separately chooses to support it.
- Do not add schema directly inside an article when the theme already emits `NewsArticle`, organization, website, and breadcrumb data.
- Do not invent statistics, quotations, or repeated keyword variants for GEO.
- Do not treat experimental GEO percentage lifts as guaranteed platform results.

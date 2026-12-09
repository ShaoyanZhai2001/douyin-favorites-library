# Flexible topic taxonomy

Use this only as a starting vocabulary. A personal library should be easier to search than a platform's formal taxonomy, so combine or split areas to match the user's collection and goals. The user can rename, add, or remove labels at any time.

## Suggested subject areas

Use one main subject and optional subtopics. A work may belong to more than one subject when its content genuinely spans them.

- **生活与日常**：生活记录、生活技巧、家居家装、消费与好物
- **健康与运动**：健身、减脂、饮食与营养、健康科普、体育项目、运动装备
- **美食与饮品**：烹饪教程、探店、试吃测评、食材、饮食文化
- **科技与数字生活**：AI、软件、编程、数码产品、技术科普、产品测评
- **教育与职业**：学习方法、语言、考试、职业技能、职场、效率与个人管理
- **财经与商业**：理财、投资、商业案例、创业、经济新闻
- **出行与自然**：旅行攻略、旅行记录、户外、动植物、自然科学
- **文化与艺术**：历史、人文、传统文化、文学、艺术、摄影、手工
- **影视与娱乐**：影视解说、影视混剪、综艺、明星、动漫、网络剧情
- **音乐与舞蹈**：歌曲、演奏、音乐教学、歌单剪辑、舞蹈
- **游戏**：攻略、实况、评测、电竞、剧情和二创
- **情感与关系**：情感故事、亲密关系、心理知识、家庭与亲子
- **时尚与美妆**：穿搭、美妆、护肤、造型、产品测评
- **宠物与动物**：宠物日常、训练护理、动物科普
- **汽车与交通**：车型测评、驾驶、维修养护、交通知识
- **社会与时事**：公共议题、新闻解读、社会观察
- **农业与乡村**：种植养殖、农业技术、乡村生活、乡村美食
- **创作与营销**：短视频制作、剪辑、账号运营、文案、设计、内容工具
- **混合 / 待判断**：只在描述不足、多个主题并重或来源内容互相矛盾时使用，并写明缺少什么证据。

This list draws on categories visible in Douyin's video topic directory (including education, culture, technology, workplace, lifestyle, sports, finance, food, and entertainment) and the Juliang Xingtu content-label specification (which adds finer subtypes such as fitness, music editing, tutorials, reviews, and travel guides). Those systems classify platform content and creators; they are references, not mandatory labels for the user's library.

## Keep three label dimensions separate

1. **Subject**: what the video is about, such as `科技与数字生活 > Python` or `健康与运动 > 减脂`.
2. **Format**: how it presents the material, such as `教程`, `测评`, `个人经历`, `科普`, `访谈`, `影视解说`, `剧情`, `vlog`, or `观点`.
3. **User intent/status**: why the user kept it or what they plan to do, such as `待实践`, `复习`, `购买参考`, `灵感`, `已看`, or `已完成`.

Do not infer a user's reason for saving a video from its topic. Ask or leave the intent field blank if they have not said why.

## Classification rules

- Use the actual available caption, `high_quality_text`, title, tags, and metadata. Name which evidence supports a classification when the content is thin.
- Prefer a specific subtopic when it is clear; retain a broad parent for browsing. Avoid a long list of near-duplicate tags.
- Use multi-labeling when needed (for example, a recipe video about high-protein meals can be `美食与饮品 > 烹饪教程` and `健康与运动 > 饮食与营养`).
- If the text is only a title, hashtag, or short caption, mark classification confidence as low and do not invent the unseen video's content.
- Treat medical, weight-loss, financial, and legal recommendations as the creator's claims. Preserve the link and distinguish evidence-based instruction from anecdote or promotion; do not endorse a claim merely by categorizing it.

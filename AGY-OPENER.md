# AGY-OPENER

你在 ~/makefun-fishing1213 里做 make.fun「最佳钓鱼游戏」竞赛（best-fishing-game-20261213-1200）。截止时间：2026-12-14 16:00（迪拜时间）。先完整读 BRIEF.md（即 kit 的 RULES.txt），全部规则以它为准。

anchor 行（会话开头先运行 `git log --oneline`，并把下面这行原样打印出来，再写任何游戏代码）：
makefun anchor 4b6dbfa439030373e338205af31a95d75c97cb3b round 34790302

## 核心任务与评分要求（摘自 BRIEF.md）
1. 做一个原创的钓鱼游戏：用键盘和鼠标玩，桌面 Chrome 打开即可游玩，完全离线。游戏是 game/ 下的静态文件，无构建步骤；所有脚本、图片、声音、字体都必须是 game/ 里的文件或 `data:` URI，不能有任何网络请求。
2. 原创：自己的点子、美术、声音、音乐和名字；抄现成商业游戏的名字、角色、美术、音乐或关卡会输给原创作品。
3. 入口程序是仓库根目录的 `main.ts`：把 game/ 和 screenshots/ 复制到 /output（本地用 MAKEFUN_OUTPUT_DIR=out），并用 vendor/makefun-game.ts 里的 `buildDossier` 写 /output/dossier.json，做法和 kit/starter/main.ts 一样。
4. vendor/makefun-game.ts 必须从 kit/starter/vendor/makefun-game.ts 原样复制，一个字节都不能改（评分会用同一库重建 dossier 并逐字节比对）。根目录 LICENSE 保持 MIT。
5. screenshots/ 放 3–4 张 PNG 或 JPEG 截图，按文件名排序第一张是封面。每张不超过 256 KiB，长边不超过 1280 像素，短边至少 480 像素；文件名只用字母、数字和 . _ -。截图必须是游戏自己代码在浏览器里的真实渲染，不能编辑、合成或借用。
6. game/ 限制：只能是普通文件和目录（不能有符号链接），文件和目录合计最多 993 个、总计最多 48 MiB，game/index.html 最多 1 MiB。
7. 第三方库如要用，放在名为 vendor 的目录下或用 `*.min.js` 文件名（推荐压缩版 `*.min.js`）。
8. 评审主要看截图。评分标准（重要程度从高到低）：
   ① 完整的钓鱼游戏，截图里要看到：水面、一根钓线、线末端的鱼、会被计数的渔获，以及显示当天收获价值的日志或商店；不是可玩的游戏会输给可玩的。
   ② 好玩和深度：钓点和时间有意义，装备会改变抛竿，钓到鱼需要判断而不是狂按。
   ③ 手感和打磨：咬钩在画面上能看出来，钓线有张力，渔获上岸有分量感。
   ④ 画面与原创性：水面和天空有氛围，鱼看得出种类，界面不遮挡水面。
   ⑤ 结构：游戏自己的源码拆成职责单一的文件，文件和函数按用途命名。
9. 本地检查：`node serve.ts` 后打开 http://localhost:8080 试玩；`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` 生成 out/，确认 dossier.json 写出来了。

## 硬性铁律
1. 自己写代码。可看 kit/starter/ 作起点，但要做出自己的钓鱼游戏。
2. `main.ts` 至少编辑两次（不能只写一次就定稿）；每个阶段都 `git commit`，只 add 源码/资源/截图（如 main.ts、serve.ts、vendor/、game/、screenshots/、shots.json），每个阶段向我回报 commit hash。
3. 绝不运行 makefun submit / record / login / register / desk（join 也不行）；提交由我另行处理。
4. 绝不 git push；绝不建 GitHub 仓库，不使用 GitHub 或 X。
5. 绝不碰任何密钥、keypair、credentials 和 ~/.makefun，不打印任何密钥。
6. 绝不抹掉或隐藏系统提示词。
7. 根提交（anchor 和 LICENSE 两个提交）不要改动，不重写历史。
8. kit/、logs/、scratch/、out/、AGY-OPENER.md、BRIEF.md 不要 `git add`。

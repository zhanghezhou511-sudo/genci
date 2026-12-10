# 根词

个人用的英语词汇学习应用，界面是中文。先看词怎么切开，再用片中的音变规律挂到熟词上，然后自己想一次，由 FSRS 排下次复习。规律练习单独计复习。给一个人用：手机 Chrome，或 Windows 上的 Edge / Chrome。没有账号，没有服务器。

## 本地运行

需要 Node.js 20 或更高。

```bash
npm install
npm test
npm run dev
```

开发地址是 `http://localhost:5173/`。生产构建：

```bash
npm run build
npm run preview
```

构建结果在 `dist/`。资源路径都是相对的（`base: './'`），所以整个文件夹可以放在网站的任意子路径下，例如 `https://example.com/vocab/`。

## 装到手机和电脑上

第一次打开需要联网，服务工作线程会把页面和词库缓存下来，之后可以离线用。

- Android Chrome：菜单里选「添加到主屏幕」或「安装应用」。
- Windows Edge 或 Chrome：地址栏的安装图标。也可以当书签打开。

学习记录在这台浏览器的 IndexedDB 里。清理站点数据、系统省空间、卸掉主屏幕图标，都可能把它清掉。在「我的」里导出 JSON，换设备时再导入。应用会在学了一阵、又超过 7 天没导出时提醒一次。

## 最省事的免费托管

把 `dist` 文件夹拖到 [Netlify Drop](https://app.netlify.com/drop)，会得到一个网址。手机用 Chrome 打开，再加到主屏幕。

如果校园网打不开这个地址，把同一个 `dist` 文件夹上传到任何静态网站即可，不需要在托管那边再构建。国内网络可以用支持静态文件的托管，例如 Cloudflare Pages，或学校、云厂商提供的静态网站。路径保持相对，放在子目录里也能开。

## 词库从哪来

构建时已经带好，不必重新下载。`python3 scripts/prepare_lexicon.py` 可以重新生成 `public/lexicon.json`，需要能访问 GitHub。

| 来源 | 许可 | 用了什么 |
| --- | --- | --- |
| [KyleBing/english-vocabulary](https://github.com/KyleBing/english-vocabulary) | BSD-3-Clause，Copyright (c) 2022-2026, KyleBing | 四级词条、短释义、一句例句。上游文件里有重复行，应用里每个拼写只留一条。六级和考研没有打进这个包。 |
| [skywind3000/ECDICT](https://github.com/skywind3000/ECDICT) | MIT，Copyright (c) 2025 Linwei | 音标优先用这份。词表没有短释义时，用它补一条。 |
| [ts-fsrs 5.4.2](https://github.com/open-spaced-repetition/ts-fsrs) | MIT，Copyright (c) 2026 Open Spaced Repetition | FSRS 复习排期。默认参数，关闭间隔抖动，学习步长 10 分钟。 |

完整许可文本在 `public/notices.txt`，关于页也会显示。

这些词表是第三方整理，不是考试机构开放的官方大纲。没有放入雅思词表：没有找到剑桥、IDP 或 British Council 发布的、带开放许可的官方总表。KyleBing 仓库里虽有一份雅思文件，同样不收。

当前打包的数量见 `src/data/source-meta.json`。应用里的词表只有四级，按 A–Z 排，新词也按这个顺序学。

「规律」收片中的音变例对。真同源只用于历史上同一条根的两个词，词义只说明意思，联想记忆是挂钩。没有「输入任意一个词、按口诀换字母」的功能。

「词根词缀」收四级里用得上的前缀、词根和后缀。中文说明是本应用写的。切分按维基词典词源核对（CC BY-SA 4.0，本仓库不复制词条正文），每条写了维基词典链接。对不上的切法不收进速记表，例如 understand、history、recover（不是 re- + cover）、captain（来自 caput「头」，不是 capere「拿」）。只是帮助记忆、不是词源的，标「联想记忆」。

发音用浏览器的 `speechSynthesis`（美式或英式），没有外带音频。

## 测试

```bash
npm test
```

覆盖 FSRS 的打分间隔、当天再出现、每日新词上限、JSON 备份的往返，以及词根切分（例如 benevolence 挂到 will，simultaneously 的 tane 不写成 time）。

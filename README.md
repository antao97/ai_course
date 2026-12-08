# 人工智能课堂案例

一套面向人工智能通识课堂的互动案例。每个案例对应一个可以动手操作网页，用来观察机器智能发展史上的一个关键想法。案例按时间顺序排列，从 1950 年的 Theseus 迷宫一直到 2023 年的 MusicGen。

所有页面都是静态网页，不需要登录，在浏览器中直接打开即可使用。

## 课堂案例

| 序号 | 案例 | 时间 | 观察什么 | 网址 |
| --- | --- | --- | --- | --- |
| 01 | Theseus 迷宫 | 1950 年前后 | 一只木鼠怎样“记住”走过的路：第一次探索迷宫，第二次利用留下的记录直接走通。 | [打开页面](https://antao97.github.io/ai_course/%E8%AF%BE%E5%A0%82%E6%A1%88%E4%BE%8B/01_Theseus%E8%BF%B7%E5%AE%AB/01_Theseus%E8%BF%B7%E5%AE%AB.html) |
| 02 | ILLIAC 生成与筛选 | 1955 年起 | 把一部分作曲判断写成可执行的筛选过程：机器先生成候选音符，再按规则筛选。 | [打开页面](https://antao97.github.io/ai_course/%E8%AF%BE%E5%A0%82%E6%A1%88%E4%BE%8B/02_ILLIAC%E7%94%9F%E6%88%90%E4%B8%8E%E7%AD%9B%E9%80%89/02_ILLIAC%E7%94%9F%E6%88%90%E4%B8%8E%E7%AD%9B%E9%80%89.html) |
| 03 | ELIZA 对话程序 | 1966 年 | 它真的听懂了吗：逐句拆开一段对话，看哪个词触发了规则，你的哪半句话被搬进了回答。 | [打开页面](https://antao97.github.io/ai_course/%E8%AF%BE%E5%A0%82%E6%A1%88%E4%BE%8B/03_ELIZA%E5%AF%B9%E8%AF%9D%E7%A8%8B%E5%BA%8F/03_ELIZA%E5%AF%B9%E8%AF%9D%E7%A8%8B%E5%BA%8F.html) |
| 04 | SHRDLU 积木世界 | 1968—1970 年 | 机器怎样把“它”变成一块积木：在一个有限的积木场景中，把一句话和物体、动作联系起来。 | [打开页面](https://antao97.github.io/ai_course/%E8%AF%BE%E5%A0%82%E6%A1%88%E4%BE%8B/04_SHRDLU%E7%A7%AF%E6%9C%A8%E4%B8%96%E7%95%8C/04_SHRDLU%E7%A7%AF%E6%9C%A8%E4%B8%96%E7%95%8C.html) |
| 05 | 音乐演奏反馈与控制 | 1984 年、1987 年 | 独奏慢下来，伴奏怎样不把它落下：观察“演奏、感知、调整伴奏”这条闭环。 | [打开页面](https://antao97.github.io/ai_course/%E8%AF%BE%E5%A0%82%E6%A1%88%E4%BE%8B/05_%E9%9F%B3%E4%B9%90%E6%BC%94%E5%A5%8F%E5%8F%8D%E9%A6%88%E4%B8%8E%E6%8E%A7%E5%88%B6/05_%E9%9F%B3%E4%B9%90%E6%BC%94%E5%A5%8F%E5%8F%8D%E9%A6%88%E4%B8%8E%E6%8E%A7%E5%88%B6.html) |
| 06 | MYCIN 规则推理 | 20 世纪 70 年代 | 一条“如果……那么……”能推进到哪里：从真实的 RULE037 出发，看目标怎样触发追问，置信度怎样合并。 | [打开页面](https://antao97.github.io/ai_course/%E8%AF%BE%E5%A0%82%E6%A1%88%E4%BE%8B/06_MYCIN%E8%A7%84%E5%88%99%E6%8E%A8%E7%90%86/06_MYCIN%E8%A7%84%E5%88%99%E6%8E%A8%E7%90%86.html) |
| 07 | MusicGen 文字与旋律 | 2023 年 | 同一段旋律为什么能变成另一种音乐：固定旋律、改变文字条件，听见条件怎样影响配器与节奏。 | [打开页面](https://antao97.github.io/ai_course/%E8%AF%BE%E5%A0%82%E6%A1%88%E4%BE%8B/07_MusicGen%E6%96%87%E5%AD%97%E4%B8%8E%E6%97%8B%E5%BE%8B/07_MusicGen%E6%96%87%E5%AD%97%E4%B8%8E%E6%97%8B%E5%BE%8B.html) |

## 使用说明

- 每个页面都分为三部分：动手演示、看看真实系统、我的观察。建议先动手操作，再看历史资料，最后记录观察结果。
- 页面里的演示都是为教学做的简化模拟，不是原始程序。例如 ELIZA 页面是中文规则演示，MusicGen 页面没有调用神经网络。各页面开头都写明了简化的范围。
- 第 05 页演示音乐跟随，第 07 页演示音乐生成，需要浏览器允许播放声音。

## 仓库结构

```
.
├── 课堂案例/
│   ├── 01_Theseus迷宫/
│   │   ├── 01_Theseus迷宫.html      # 页面
│   │   └── assets/                  # 页面用到的图片、视频
│   ├── 02_ILLIAC生成与筛选/
│   ├── 03_ELIZA对话程序/
│   ├── 04_SHRDLU积木世界/
│   ├── 05_音乐演奏反馈与控制/
│   ├── 06_MYCIN规则推理/
│   └── 07_MusicGen文字与旋律/
├── .github/workflows/pages.yml      # 自动发布到 GitHub Pages 的脚本
├── .gitignore
└── .nojekyll
```

## 更新页面

页面通过 GitHub Pages 发布。每次向 `main` 分支推送改动后，仓库会自动重新发布，通常一两分钟后生效。发布进度可以在仓库的 [Actions](https://github.com/antao97/ai_course/actions) 页面查看。

新增案例时，在 `课堂案例` 下新建文件夹，把页面用到的文件放进同一个文件夹的 `assets` 子文件夹，页面里的链接使用相对路径，然后把新的网址补充到上面的表格里。

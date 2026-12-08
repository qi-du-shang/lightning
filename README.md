# lightning-bg

给任何网页铺一层**会动的雷暴海面**当背景：体积云、分形闪电、近中远三种落雷、海面倒影、雨丝。

一行引入，不写 importmap，不改你的样式，不抢键盘和点击。

![preview](./preview.png)

## 一、放到 GitHub 上

1. 新建仓库，把整个目录推上去（`dist/lightning-bg.js` 要提交，它就是产物）。
2. 开 GitHub Pages：`Settings → Pages → Source: Deploy from a branch → main / (root)`。
3. 引用地址二选一：

```
# 走 jsdelivr（有 CDN 缓存，推荐）
https://cdn.jsdelivr.net/gh/你的用户名/你的仓库@main/dist/lightning-bg.js

# 走 Pages
https://你的用户名.github.io/你的仓库/dist/lightning-bg.js
```

## 二、页面里接两行

```html
<script src="https://cdn.jsdelivr.net/gh/你的用户名/你的仓库@main/dist/lightning-bg.js"></script>
```

脚本一加载就自己铺满视口，背景层固定在 `z-index:-1`、`pointer-events:none`。

**唯一需要配合的一步**：底色写在 `html` 上，`body` 保持透明。

```css
html { background: #070a12; }
body { background: transparent; margin: 0; }
```

`z-index:-1` 的层会被 `body` 自己的 `background-color` 盖住（画序上 body 背景在负 z 层之上），
所以底色挪到 `html` 就正常了。你的内容原样排版、原样滚动，不需要任何包装容器。

不想动 `body` 的话，用另一个方向：

```js
window.LIGHTNING_BG_OPTIONS = { zIndex: 1 };   // 背景压到内容上层
```
```css
.content { position: relative; z-index: 2; }   /* 内容再抬一层 */
```

## 三、参数

在脚本**之前**写全局配置即可：

```html
<script>
window.LIGHTNING_BG_OPTIONS = {
  quality: 'auto',   // 'low' | 'auto' | 'high'
  opacity: 1,        // 0~1，想让文字更好读就压到 .5~.7
  fps: 30,           // 背景不需要 60 帧
  interactive: false // true = 点一下就有雷，默认不抢点击
};
</script>
```

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `container` | `null` | 挂到哪个元素下，默认 `body`（`position:fixed` 铺满视口） |
| `zIndex` | `-1` | 背景层级；`-1` 在内容下面 |
| `opacity` | `1` | 整层透明度 |
| `quality` | `'auto'` | `low`=10 步体积云；`auto`=手机 13/桌面 20；`high`=22 步（接近离线画质） |
| `fps` | `30` | 渲染帧率上限 |
| `interactive` | `false` | `true` 时点击唤雷 |
| `keys` | `false` | `true` 时空格连击（需配合 `interactive`） |

## 四、手动控制

```html
<script data-manual src=".../lightning-bg.js"></script>
<script>
  const bg = LightningBG.mount({ quality: 'high', opacity: .8 });
  bg.strike();            // 来一道
  bg.burst();             // 来一组（远/中/近随机组合）
  bg.pause(); bg.play();
  bg.setOpacity(.55);
  bg.resize();            // 容器尺寸变了手动叫一下
  bg.destroy();           // 拆干净（GL 资源、事件、DOM 全清）
</script>
```

`data-manual` 用来关掉自动挂载。

## 五、为什么它是"能直接用的"

- **单文件 502 KB**：three r160 + 后处理全打进去了。引用方不需要 npm、不需要 CDN、不需要 importmap。
  （顺带解决一个坑：如果走 ESM 裸导入 `import ... from 'three'`，就得在宿主页面写 importmap，
   而一个页面只允许一个 importmap，会跟宿主自己的冲突。）
- **Shadow DOM 隔离**：canvas 在 shadow root 里，宿主的 `canvas{width:100%}`、`*{box-sizing}` 之类进不去。
- **不抢事件**：背景层 `pointer-events:none`；默认不监听 `keydown`。
- **不拖累主页面**：默认 30fps 封顶、`document.hidden` 时完全停画、帧时间连续 90 帧超 34ms 自动降像素比。
- **响应式**：竖屏时水平视场会被 aspect 压窄，所以给水平半宽设了下限，自动把垂直视场撑到 66°；
  落雷的横坐标也按屏幕实际水平视场撒点，手机上不会跑到画外。

## 六、自己改

```bash
npm install
npm run build      # 产出 dist/lightning-bg.js
```

源码在 `src/lightning-bg.mjs`，关键常量都在文件顶部：
`EYE_Y / CLOUD_Y / FOV / LOOK_Y`（尺度与视场）、`KIND`（远中近三档的距离与光晕）、
`PERF`（画质档）、`FLICKER`（频闪曲线）。

## 七、已知边界

- 手机上 13 步体积云是权衡后的结果；`quality:'high'` 在中低端手机会掉帧。
- 背景是 `position:fixed`，如果宿主某个祖先带 `transform/filter`，固定定位会失效（挂 `container` 时注意）。
- 不对 `WebGL2` 做降级：没有 WebGL2 的旧设备上不会显示。

## License

MIT。`dist/lightning-bg.js` 内含 three.js（MIT）。

> （注：部分内容由豆包 AI 生成）
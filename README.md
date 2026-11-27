# Quadratic Function Simulator

[English](#english) | [中文](#中文)

---

## English

An interactive, single-file web app for learning quadratic functions. Change **a**, **b** and **c** and watch the parabola and the full step-by-step solution update in real time, including a **cross-multiplication (十字相乘法)** diagram.

> 📸 Add a screenshot here, e.g. `![Screenshot](screenshot.png)`
> 🔗 Live demo (after enabling GitHub Pages): `https://<your-username>.github.io/<repo-name>/`

### Features

- **Live graph** on a canvas (x and y from −10 to 10) with the y-intercept, x-intercepts and turning point marked.
- **Sliders and exact number inputs** for a (−5 to 5) and b, c (−10 to 10).
- **Preset buttons**: basic, inverted, narrow, wide, and four cross-multiplication examples.
- **Always-consistent formula** at the top: `f(x) = ax² + bx + c` (b and c show as 0 when missing).
- **Step-by-step solution**:
  1. Shape (opens up or down)
  2. y-intercept
  3. Roots, using cross-multiplication, a common factor, or the quadratic formula
  4. Axis of symmetry
  5. Maximum / minimum point
  6. Sketch instructions
- **Cross-multiplication diagram** with colour-coded arrows showing which terms multiply, the cross products, and how they add up to b.
- **Stacked fractions** (numerator over denominator) when a, b and c are whole numbers.
- Responsive layout for desktop and mobile.

### How the roots are found

| Case | Method |
| --- | --- |
| a, b, c are integers, c ≠ 0 and the quadratic factorises | Cross-multiplication |
| c = 0 | Take out the common factor x |
| Otherwise, D > 0 | Quadratic formula |
| D = 0 | One repeated root, x = −b ÷ 2a |
| D < 0 | No real roots |

### Cross-multiplication example

For `2x² + 7x + 6`:

```
x            2      |    4x
                    |
2x           3      |    3x
------------------------------
2x²          6      |    7x
```

- Left column: factors of a (x × 2x = 2x²)
- Middle column: factors of c (2 × 3 = 6)
- Right column: cross products (2x × 2 = 4x and x × 3 = 3x), and 4x + 3x = 7x = b ✓
- Result: (x + 2)(2x + 3) = 0, so x = −2 or x = −3/2

### Getting started

No build step and no dependencies. It is plain HTML, CSS and JavaScript.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

Then open `quadratic-simulator.html` in your browser. (Rename it to `index.html` if you want GitHub Pages to serve it at the root.)

### Deploy with GitHub Pages

1. Rename `quadratic-simulator.html` to `index.html`.
2. Push to GitHub.
3. Go to **Settings → Pages**, choose your branch and the `/ (root)` folder, then save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

### Tech stack

- HTML5, CSS3 (grid, flexbox, custom properties)
- Vanilla JavaScript
- Canvas API for the graph, inline SVG for the cross-multiplication diagram

### Notes

- a cannot be 0 (that would make the function linear). Setting a to 0 resets it to 0.1.
- The graph labels use decimals; the written solution uses fractions for integer inputs.

### License

Add a license of your choice, for example [MIT](https://choosealicense.com/licenses/mit/).

---

## 中文

一个用来学习二次函数的交互式网页，只有一个 HTML 文件。调整 **a、b、c**，抛物线和完整的解题步骤会实时变化，其中包括**十字相乘法**图解。

> 📸 在这里放一张截图，例如 `![截图](screenshot.png)`
> 🔗 在线演示（开启 GitHub Pages 后）：`https://<你的用户名>.github.io/<仓库名>/`

### 功能

- **实时图像**：x、y 范围 −10 到 10，标出 y 轴截距、x 轴截距和顶点。
- **滑块和精确数值输入**：a 范围 −5 到 5，b、c 范围 −10 到 10。
- **预设按钮**：基本、倒置、窄、宽，以及四个十字相乘例子。
- **固定格式的公式**：顶部永远显示 `f(x) = ax² + bx + c`，缺少的 b 或 c 显示为 0。
- **分步解答**：
  1. 图形形状（开口向上或向下）
  2. y 轴截距
  3. 求根：十字相乘、提取公因式或求根公式
  4. 对称轴
  5. 最大值 / 最小值点
  6. 作图提示
- **十字相乘图解**：用不同颜色的箭头标明谁乘谁，列出斜乘结果，并说明相加后等于 b。
- **竖排分数**：a、b、c 为整数时，分数以分子在上、分母在下的格式显示。
- 响应式布局，电脑和手机都能使用。

### 求根方式

| 情况 | 方法 |
| --- | --- |
| a、b、c 为整数，c ≠ 0 且可以因式分解 | 十字相乘 |
| c = 0 | 提取公因式 x |
| 其他情况，D > 0 | 求根公式 |
| D = 0 | 一个重根，x = −b ÷ 2a |
| D < 0 | 没有实数根 |

### 十字相乘例子

以 `2x² + 7x + 6` 为例：

```
x            2      |    4x
                    |
2x           3      |    3x
------------------------------
2x²          6      |    7x
```

- 左列：a 的因数（x × 2x = 2x²）
- 中列：c 的因数（2 × 3 = 6）
- 右列：斜乘结果（2x × 2 = 4x，x × 3 = 3x），4x + 3x = 7x = b ✓
- 结果：(x + 2)(2x + 3) = 0，所以 x = −2 或 x = −3/2

### 使用方法

不需要安装，也不需要构建，只用到 HTML、CSS 和 JavaScript。

```bash
git clone https://github.com/<你的用户名>/<仓库名>.git
cd <仓库名>
```

然后用浏览器打开 `quadratic-simulator.html` 即可。（如果想让 GitHub Pages 直接在根目录显示，把它改名为 `index.html`。）

### 用 GitHub Pages 发布

1. 把 `quadratic-simulator.html` 改名为 `index.html`。
2. 推送到 GitHub。
3. 打开 **Settings → Pages**，选择分支和 `/ (root)` 文件夹，然后保存。
4. 网站会发布在 `https://<你的用户名>.github.io/<仓库名>/`。

### 技术栈

- HTML5、CSS3（grid、flexbox、自定义属性）
- 原生 JavaScript
- 用 Canvas 画图像，用内联 SVG 画十字相乘图

### 说明

- a 不能为 0（否则函数变成一次函数）。把 a 设为 0 时会自动变成 0.1。
- 图上的标签用小数显示，解答步骤中整数输入会用分数显示。

### 许可证

请自行选择许可证，例如 [MIT](https://choosealicense.com/licenses/mit/)。

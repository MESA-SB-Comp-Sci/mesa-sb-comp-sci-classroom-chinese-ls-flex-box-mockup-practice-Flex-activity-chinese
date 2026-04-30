# Lens & Light — 摄影博客
### CSS 弹性盒子活动 — 引导版

你已经获得了 `index.html` 和 `style.css` 两个文件。HTML 已经完成——不要修改它。你的任务是填写缺失的 CSS 值，让你的页面与设计稿一致。

---

## 参考资料

- **弹性盒子速查表** — 你的印刷版参考资料
- **CSS-Tricks 弹性盒子指南** — https://css-tricks.com/snippets/css/a-guide-to-flexbox/
- **设计稿** — 显示你完成后页面应该是什么样子的参考图

---

## 词汇表

在整个活动中你会用到这些值。
每个值至少使用一次——有些会使用多次。

```
flex        row        column        flex-start
flex-end    center     space-around  1
```

---

## 开始之前

在 Codespaces 中并排打开这三样东西：

1. 左侧的 `style.css`
2. 实时预览（右键点击 `index.html` → Open with Live Server）
3. 设计稿参考图

每次修改后用 **Ctrl + S** 保存，继续下一步之前先检查预览。

---

## 第 1 步 — 页眉（Header）

**目标：** 标题和副标题上下堆叠，文字在**左侧**。

在你的 CSS 中找到 `.header`。你会看到两个属性的值是错误的——文件中的注释会告诉你是哪两个。

**修改 1 — flex-direction**

现在内容从左到右排列。你需要让它们从上到下排列。

哪个值能让内容上下堆叠？

```css
flex-direction: ???;
```

> **提示：** 想想表格中的列——它们是上下方向的。

**修改 2 — justify-content**

现在内容被推到了右侧。你需要把它移到左侧。

哪个值能把内容放在起点？

```css
justify-content: ???;
```

> **提示：** 一行的起点就是左侧。

**保存并检查预览。**

✅ 页眉文字在左侧了吗？如果是，进入第 2 步。

---

## 第 2 步 — 导航栏（Nav）

**目标：** 链接**并排**显示，每个链接周围有均匀的间距。

在你的 CSS 中找到 `.nav`。有两处需要修改。

**修改 1 — flex-direction**

现在内容上下堆叠。你需要让它们并排显示。

哪个值能让内容从左到右排列？

```css
flex-direction: ???;
```

> **提示：** 想想表格中的行——它们是横向的。

**修改 2 — justify-content**

这行代码在文件中被注释掉了。删除它两侧的 `/*` 和 `*/` 来启用它：

```css
/* justify-content: space-around; */
```

改为：

```css
justify-content: space-around;
```

**保存并检查预览。**

✅ 链接并排显示且间距均匀了吗？如果是，进入第 3 步。

---

## 第 3 步 — 横幅区（Hero）

**目标：** 标题和文字**并排**显示。

在你的 CSS 中找到 `.hero`。有两处需要修改。

**修改 1 — flex-direction**

把值从 `column` 改为 `row`：

```css
flex-direction: ???;
```

**修改 2 — align-items**

完全删除这一行——当内容在一行中时不需要它：

```css
align-items: center;
```

**保存并检查预览。**

✅ 标题和文字并排显示了吗？如果是，进入第 4 步。

---

## 第 4 步 — 主内容区（Main）

**目标：** 侧边栏和图片**并排**显示。

在你的 CSS 中找到 `.main`。这个规则缺少两样东西——文件中的注释会告诉你在哪里添加。

**添加第 1 行 — display**

在 `.main { }` 内的第一行输入：

```css
display: flex;
```

**添加第 2 行 — flex-direction**

在下一行输入：

```css
flex-direction: ???;
```

哪个值能让侧边栏和图片并排显示？

> **提示：** 并排意味着从左到右。

**保存并检查预览。**

✅ 侧边栏紧靠图片了吗？如果是，进入第 5 步。

---

## 第 5 步 — 侧边栏（Sidebar）

**目标：** 照片信息**从上到下**堆叠。

在你的 CSS 中找到 `.sidebar`。需要修改一个值。

现在内容从左到右排列。把值改为从上到下堆叠。

```css
flex-direction: ???;
```

> **提示：** 你在第 1 步用过这个值。

**保存并检查预览。**

✅ 相机信息垂直堆叠了吗？如果是，进入第 6 步。

---

## 第 6 步 — 图片区（Images）

**目标：** 两张照片**从上到下**堆叠，并且均等填充空间。

在你的 CSS 中找到 `.images`。

**修改 1 — flex-direction**

把值改为让照片上下堆叠：

```css
flex-direction: ???;
```

在你的 CSS 中找到 `.photo`。

**修改 2 — flex**

现在值是 `0`。把它改成让两张照片均等分配空间的值：

```css
flex: ???;
```

> **提示：** 看看页面顶部的词汇表——哪个数字能让内容均等分配空间？

**保存并检查预览。**

✅ 两张照片上下堆叠且高度相同了吗？如果是，进入第 7 步。

---

## 第 7 步 — 页脚（Footer）

**目标：** 页脚内容在**左侧**显示。

在你的 CSS 中找到 `.footer`。修改 `justify-content` 的值，让内容移到左侧：

```css
justify-content: ???;
```

> **提示：** 左侧就是一行的起点。

**保存并检查预览。**

✅ 页脚文字在左侧了吗？

---

## 完成了！

你的页面现在应该与设计稿一致。逐项检查：

- [ ] 页眉文字在左侧
- [ ] 导航链接并排显示且间距均匀
- [ ] 横幅区标题和文字并排显示
- [ ] 侧边栏和图片并排显示
- [ ] 侧边栏信息从上到下堆叠
- [ ] 两张照片上下堆叠且高度相同
- [ ] 页脚内容在左侧

如果有任何地方不对，回到那个步骤重新阅读提示。

---

## 加分挑战 — 有趣的惊喜

每次只试一个。如果想回到原来的效果，用 **Ctrl + Z** 撤销。

- 在 `.body` 中把 `flex-direction: column` 改为 `flex-direction: column-reverse` — 会发生什么？
- 在 `.nav` 中把 `space-around` 改为 `space-between` — 有什么变化？
- 在 `.header` 中把 `flex-direction` 改回 `row` — 标题和副标题会发生什么？

撤销之前先写下你观察到的内容。

---

## 加分挑战 — 响应式字体大小

文件中所有字体大小都使用 `px`，这是一个固定单位。试着把一些改成 `rem`，让字体能够响应用户的浏览器设置。

| px | rem |
|----|-----|
| 11px | 0.7rem |
| 12px | 0.75rem |
| 13px | 0.85rem |
| 14px | 0.9rem |
| 18px | 1.125rem |
| 22px | 1.375rem |

每次修改后刷新页面查看效果。

---

## 挑战任务

你已经完成了主要布局——做得很好！下面的挑战需要你在页面中添加新的区域。HTML 已经为你写好了，复制粘贴到 `index.html` 中指定的位置，然后在 `style.css` 中完成 CSS。

---

### 挑战 1 — 图片画廊区域

添加一排照片卡片，当空间不足时自动换到下一行。

**第 1 步** — 复制这段 HTML，粘贴到 `index.html` 中 `.main` 的结束 `</div>` 之后：

```html
<div class="gallery">
  <div class="gallery-heading">Gallery</div>
  <div class="gallery-grid">
    <div class="gallery-card">Photo 1</div>
    <div class="gallery-card">Photo 2</div>
    <div class="gallery-card">Photo 3</div>
    <div class="gallery-card">Photo 4</div>
    <div class="gallery-card">Photo 5</div>
    <div class="gallery-card">Photo 6</div>
  </div>
</div>
```

**第 2 步** — 在你的 CSS 中找到 `.gallery-grid`，填写四个 `???` 值：

- `display` — 什么属性能开启弹性盒子？
- `flex-wrap` — 哪个值能让内容移到下一行？（不是 `nowrap`）
- `gap` — 选择一个值，例如 `12px` 或 `16px`
- `justify-content` — 你希望卡片如何分布间距？

> **提示：** 在速查表上查看 `flex-wrap`。

✅ 六张卡片是否以行排列，并在窗口变窄时自动换行？

---

### 挑战 2 — 关于我区域

添加一个区域，左侧是个人照片，右侧是简介文字。

**第 1 步** — 复制这段 HTML，粘贴到 `index.html` 中 `.gallery` 的 div 之后：

```html
<div class="about">
  <div class="about-image">Photo</div>
  <div class="about-content">
    <div class="about-name">Your Name</div>
    <div class="about-bio">Write a short bio about yourself here.</div>
    <div class="about-tags">
      <div class="about-tag">Portrait</div>
      <div class="about-tag">Street</div>
      <div class="about-tag">Golden Hour</div>
    </div>
  </div>
</div>
```

**第 2 步** — 在你的 CSS 中找到 `.about`、`.about-content` 和 `.about-tags`，填写 `???` 值。

先回答这些问题：

- `.about` — 照片和文字应该并排还是上下堆叠？
- `.about-content` — 名字、简介和标签应该上下堆叠还是并排？
- `.about-tags` — 标签应该并排显示吗？

> **提示：** 你会同时用到 `row` 和 `column`——仔细看设计稿中每个部分的样子。

✅ 照片在左侧，简介文字在旁边了吗？标签并排显示了吗？

---

### 挑战 3 — 你自己的区域

设计并创建你自己的区域。所有内容由你决定。

**第 1 步** — 决定你的区域要显示什么：
- 一个联系信息行，名字和邮箱并排显示
- 一句你喜欢的摄影师的名言，居中显示
- 一个数据行——拍摄照片数、到过的地点、拍摄年数

**第 2 步** — 在 `index.html` 中添加你的 HTML，使用你自己创建的类名。

**第 3 步** — 在 `style.css` 底部写 CSS 规则。至少使用**两个弹性盒子属性**。

> **小技巧：** 从在父元素上写 `display: flex` 开始。每次只添加一个属性，添加后保存查看效果。

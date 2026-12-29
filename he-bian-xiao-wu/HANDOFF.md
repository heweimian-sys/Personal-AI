# 交接：河边小屋动态交互升级

## 定位
Immersive Interactive Storytelling / Interactive Picture Book。严格保留六张插画的美术风格、蓝白配色、丝网印刷颗粒、纸张纹理、文字与构图；不重新设计 UI；动态服务于插画与故事。

## 架构现状
- 单文件 `index.html`（约 7MB，六张原画以 base64 内嵌），无构建步骤。
- 滚动进度 scrub 叙事 + Canvas 2D 环境动效层；第三幕《浪涌》额外一块 WebGL 画布做 GLSL 局部水面 Shader。
- 已实现（浪涌）：天空/月亮不动，远水位移约1.4px、前景约6px；月晕约10.5s呼吸；120颗银白颗粒沿光河；指针划水衰减涟漪；滚动速度搅动波浪；移动端降级；prefers-reduced-motion 静止；WebGL 不可用回退原图。

## 动画系统要求
1. Ambient：不操作也有克制生命感。2. Scroll-driven：滚动控进度/镜头/转场，可反向。3. Pointer：涟漪、避让、微视差。三套协调不冲突。

## 分层素材（关键限制）
现有图为扁平背景。独立运动主体须分离 + Clean Plate 补底；无法分离用局部遮罩/Shader/环境动画。禁止在原图已有鱼/鸟/宇航员上叠加重复主体；禁止粗糙几何图形替代插画。
待补素材：每条鱼透明切图 PNG + 补全水面 clean plate；鸟、宇航员同理。

## 动效审美
Cinematic / Organic / Subtle / Secondary Motion / Natural Easing / Visual Continuity。安静诗意细腻克制，有加减速、惯性、余韵；避免同步与机械匀速。
禁止：全屏反复缩放、背景上下漂浮、大面积霓虹、无意义粒子、鼠标炫光拖尾、廉价淡入淡出、塑料3D、整图波浪扭曲、破坏纸纹与轮廓。

## 性能
桌面60fps；移动动态降级；rAF 协调；不可见暂停；reduced-motion；WebGL 回退。

## 下一步建议
把浪涌的水面 Shader 方法推广到其余五幕（逐幕试验、截图验收），或先补分层素材让鱼真正摆尾游动、跃起抛物线带水花。

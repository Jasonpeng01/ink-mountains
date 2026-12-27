# 一笔江山 · Ink Mountains

[在线落笔](https://jasonpeng01.github.io/ink-mountains/) · [下载单文件源码](https://github.com/Jasonpeng01/ink-mountains/raw/refs/heads/main/index.html)

用鼠标或手指画一条山脊，看山石、松树和薄雾顺着笔势出现。整幅画在浏览器里生成。

![晴岚下的水墨山水与渡船](preview.jpg)

## 试着画一幅

用现代浏览器打开 [index.html](index.html) 的本地副本。无需安装依赖或启动服务器。

1. 在画面中横向拖动，画出远山的轮廓。点水面看涟漪，点天空惊起飞雁。
2. 从晴岚切到晚照、烟雨、暮雪或月夜。打开「听琴」后，落笔会触发声音。
3. 用「题字」落款，再选「存画」导出图片。「换一卷」会生成新景。

## 实现

HTML、样式与 JavaScript 都在一个文件中。Canvas 负责分层绘制地貌、水面与动态细节，Web Audio 负责声音。音频需要用户手动开启。

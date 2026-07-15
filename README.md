# R9000P 2025 Linux 低音不响

# 环境
联想R9000P 2025，用的ArchLinux，桌面环境是Niri+DMS，原本用的是zen内核，但是解决这个问题得换到主线内核

# 症状
如标题所言，电脑中四个扬声器只有两个高音扬声器在响，两个低音扬声器完全没有声音

# 问题的根本原因
R9000P 2025的音频系统不是传统的HDA方案，而是HDA + I2S的混合结构，虽然在显示上ALC287有两个引脚（一个对应高音，另一个对应低音）用于扬声器，但是管理低音扬声器的引脚并没有实际引出，而是需要通过AW88399来控制两个低音扬声器

# 问题解决
我主要通过终端的AI Agent解决。[这里是让AI Agent将解决过程中发生的事情记录下来的文档](audio-fix-log.md)。期间AI从网上找到了nadimkobeissi和Marco Giunta的解决方案，但是他们最初的目的并不是解决这款机型的，所以直接搜这款机型找不到解决方案（我就是没找到）。在此之前我还看了Reddit另一个[帖子](https://www.reddit.com/r/Ubuntu/comments/1q0d6tt/solved_lenovo_thinkbook_16p_g6_iax_legion_7/)用于解决CS35L56机型的问题，这个的原理我感觉和本文档差不多，都是解决智能放大器在Linux上的问题。

具体解决问题的方法请看[AI记录下来的文档](audio-fix-log.md)

# PS
本人是一位刚接触Arch不久的Linux小萌新，也是第一次正式的在Github上发东西，如果哪里有问题希望提出来并多多包容。
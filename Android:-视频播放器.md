# SurfaceView的坑
* **Activity退出时视频画面残**留：SurfaceView不支持动画效果，如果退出Activity设置了动画，就会出现画面残留，所以在finish前先把SurfaceView以及Player释放掉就可以解决

# OpenGLES渲染视频的坑
* **渲染出来的画面底边出现黑边**（如果是全景球渲染，就会出现一个黑圈）：SurfaceTexture的转换矩阵getTransformMatrix()一般都是单位矩阵，但蓝绿厂出产的手机（Vivo、OPPO等）不是，在渲染时，需要将该转换矩阵右乘到MVP矩阵上
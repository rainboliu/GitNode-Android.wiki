# requestLayout与invalidate
## invalidate
> 当View的appearance有改变时，会出发invalidate操作，重绘View树
> 
> View类调用invalidate只会重绘当前View，ViewGroup类调用invalidate会重绘整个View树

## requestLayout
> 重新绘制View的展示区域，调用View的requestLayout，会向上递归到顶级父View中，所以其他View的onMeasure和onLayout也会出发
> 
> 当View的边界发生变化时，可以调用requestLayout()重新绘制

## View绘制相关回调顺序
> onMeasure -> onLayout -> onDraw
> 
> 如果requestLayout和invalidate都需要调用时，建议先调用requestLayout
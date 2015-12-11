## 一、什么是SASS
SASS是一种CSS的开发工具，允许使用变量、嵌套规则、mixins、导入等高级程序语言功能，而且完全兼容CSS语法。使用SASS可以大大增快开发速度，减少重复工作，也有助于保持大型样式表结构良好。

## 二、安装与使用
SASS是ruby语言开发的工具，所以使用SASS需要有ruby环境。搭建好ruby环境后，使用gem install sass即可完成sass的安装。
安装后，使用如 sass test.scss test.css这样的指令，可以将.scss文件编译成.css文件

## 三、sass与scss语法
sass有两种语法，后缀名分别为.sass与.scss。
scss是CSS3语法的扩充版本，所有符合CSS3语法的样式表都符合scss语法。
sass不使用分号，用换行来分割属性，用缩进设定嵌套层级。缩排语法具有Sass所有的特色功能，书写快速，容易阅读。
我更倾向于使用scss，因为与CSS3比较接近，使用方便。

可以通过sass-convert style.sass style.scss将两种语法互相转换

## 四、编译风格选项
```scss
expanded 没有缩进的、扩展的CSS代码
nested 嵌套缩进的CSS代码，默认值
compact 简洁格式的CSS代码
compressed 压缩的CSS代码
sass --style compressed test.sass test.css
```

## 五、监听文件或目录
一旦源文件有变动，就自动生成编译后的版本
```scss
sass --watch input.scss:output.css
```

## 六、变量
所有变量以$开头
```scss
$blue : #1875e7;
div { color : $blue; }
```
变量可以嵌套在字符串中，通过#{ ... }
```scss
$side : left;
.rounded { border-#{$side}-radius: 5px; }
```

## 七、嵌套
嵌套的程序式写法
```scss
div h1 { ... } div下h1的样式，可以这样写：
div { h1 { ... } }
```
&可以引用父元素
```scss
a { &:hover { color : $blue } }
```

## 八、注释
```scss
/* ...comments... */ 标准CSS注释，编译后保留到css中
// comment 只保留在SASS中，编译后被省略
/*! ... */ 在/*后加 ! 感叹号，表示该注释为重要注释，即使压缩编译，也会保留这行注释，通常用于声明版权信息
```
## 九、继承
允许一个选择器中继承另一个选择器的样式
```scss
.class1 { ... }
.class2 { @extend .class1; font-size: 120% }
```

## 十、Mixin
Mixin有点像C语言的宏，是可以重用的代码块
```scss
@mixin left { float: left; margin-left: 10px }
```
使用include调用这个mixin
'div { @include left; }' 这样就可以重用该代码块定义的样式
mixin的强大之处在于可以指定参数和缺省值
```scss
@mixin left($value: 10px) { float: left; margin-right: $value; }
```
使用时，需要加入参数
```scss
@include left(20px);
```
使用mixin生成浏览器前缀
```scss
@mixin rounded($vert, $horz, $radius: 10px) {
	border-#{$vert}-#{$horz}-radius: $radius;
	-moz-border-radius-#{$vert}#{$horz}: $radius;
	-webkit-border-#{$vert}-#{$horz}-radius: $radius;
	}
@include rounded(top, left);
@include rounded(top, left, 5px);
```

## 十一、颜色函数
```scss
sass提供内置颜色函数，以便生成系列颜色  
lighten(#cc3, 10%) 变淡  
darken(#cc3, 10%) 加深  
grayscale(#cc3) 灰度  
complement(#cc3) 反相
```

## 十二、条件语句
```scss
  @if 条件语句  
    @if $var1==2 { border: 1px solid; }  
    @else if $var1==3 { ... }  
    @else { ... }  
  @for @while循环  
    @for $i from 1 to 10 { .border-#{$i} { border: #{$i}px solid blue; } }  
    @while $i > 0 { ...; $i: $i-2; }  
  @each  
    @each $member in a, b, c, d { ...使用$member... }
```

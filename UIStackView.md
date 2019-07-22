## 一 前言

在iOS 9 前如果你要使用Auto Layout 实现一个线性布局，或者一些复杂布局页面，需要你添加很多约束，但是iOS 9 后有了UIStackView，彻底简化的Auto Layout 布局的约束,但是刚推出来的时候绝大多数App 还是要适配iOS8。

然而现在基本都放弃了iOS8的支持，那没有任何理由拒绝这个布局神器。

## 二 UIStackView 简介

UIStackView 可以让我使用Auto Layout的强大功能，能够轻松创建适配屏幕旋转，屏幕大小，动态布的用户界面，是它会自动为每个subview创建和添加Auto Layout constraints。当然你可以控制subview的大小和位置。可以通过选项配置subview的大小、排布以及彼此间的间距。

## 三 布局属性

可以在Storyboard 里UI组件控制器中搜索 UIStackView


# vue-router
```javascript
import Vue from 'vue';
import Router from 'vue-router';
import Home from './views/Home.vue';

Vue.use(Router);

export default new Router({
  mode: 'history', //路由的 history 模式(默认 hash 模式)
  base: process.env.BASE_URL,
  routes: [
    {
      path: '/',
      name: 'home',
      component: Home,
    },
    {
      path: '/user/:id',
      name: 'user',
      component: User,
      children: [ //子路由
        {
          // 当 /user/:id/profile 匹配成功，
          // UserProfile 会被渲染在 User 的 <router-view> 中
          path: 'profile',
          component: UserProfile
        },
        {
          // 当 /user/:id/posts 匹配成功
          // UserPosts 会被渲染在 User 的 <router-view> 中
          path: 'posts',
          component: UserPosts
        }
      ]
    },
    {
      path: '/about',
      name: 'about',
      component: () => import(/* webpackChunkName: "about" */ './views/About.vue'),
    },
  ],
});
```
```html
<div id="app">
  <h1>Hello App!</h1>
  <p>
    <!-- 使用 router-link 组件来导航. -->
    <!-- 通过传入 `to` 属性指定链接. -->
    <!-- <router-link> 默认会被渲染成一个 `<a>` 标签 -->
    <router-link to="/foo">Go to Foo</router-link>
    <router-link to="/bar">Go to Bar</router-link>
  </p>
  <!-- 路由出口 -->
  <!-- 路由匹配到的组件将渲染在这里 -->
  <router-view></router-view>
</div>
```
# 编程式的导航
```javascript
// 字符串
router.push('home')

// 对象
router.push({ path: 'home' })

// 命名的路由,携带参数
router.push({ name: 'user', params: { userId: 123 }})

// 带查询参数，变成 /register?plan=private
router.push({ path: 'register', query: { plan: 'private' }})
```
```javascript
router.replace(location, onComplete?, onAbort?)
//router.push 很像，唯一的不同就是，它不会向 history 添加新记录

<router-link :to="..." replace> //声明式
router.replace(...)  //编程式

router.go(n)
//在 history 记录中向前或者后退多少步
```
# 路由组件传参
```javascript
布尔模式
routes: [
    { 
        path: '/user/:id',
        component: User,
        props: true 
    }
  ]
对象模式
routes: [
    { 
        path: '/promotion/from-newsletter', 
        component: Promotion, 
        props: { newsletterPopup: false } 
    }
  ]
函数模式
routes: [
    { 
        path: '/search', 
        component: SearchUser,
        props: (route) => ({ query: route.query.q })
    }
  ]
```
# 路由懒加载
```
当打包构建应用时，Javascript 包会变得非常大，影响页面加载。如果我们能把不同路由对应的组件分割成不同的代码块，然后当路由被访问的时候才加载对应组件，这样就更加高效了
```
```javascript
const Foo = () => import('./Foo.vue')
const Foo = () => import(/* webpackChunkName: "group-foo" */ './Foo.vue')
const Bar = () => import(/* webpackChunkName: "group-foo" */ './Bar.vue')
const Baz = () => import(/* webpackChunkName: "group-foo" */ './Baz.vue')
```
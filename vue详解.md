# 简介

```html
html部分
    <div id="app">
        {{ message }}
    </div>
```

```javascript
js部分
    var app = new Vue({
        el: '#app',
        data: {
            message: 'Hello Vue!'
        }
    })
```

```html
结果
    Hello Vue!
```
```
vue其实就是一个Vue的类生成的一个实例,所有的属性和方法,全部通过实例化对象的时候传进去,进行构造函数的初始化
```
## 条件与循环

### v-if(控制元素的显示与隐藏)
```javascript
    div id="app">
        <p v-if="seen">现在你看到我了</p>
    </div>
```
```javascript
    var app = new Vue({
        el: '#app',
        data: {
            seen: true
        }
    })
```
### v-for
```javascript
    <div id="app">
        <ol>
            <li v-for="(todo,index) in todos">
            {{ todo.text }}
            </li>
        </ol>
    </div>
```
```javascript
    var app = new Vue({
        el: '#app',
        data: {
            todos: [
            { text: '学习 JavaScript' },
            { text: '学习 Vue' },
            { text: '整个牛项目' }
            ]
        }
    })
```
```javascript
    学习 JavaScript
    学习 Vue
    整个牛项目
```

## 事件

### v-on(事件绑定,简写@)
```javascript
    <div id="app">
        <p>{{ message }}</p>
        <button v-on:click="reverseMessage">逆转消息</button>
    </div>
```
```javascript
    var app = new Vue({
        el: '#app',
        data: {
            message: 'Hello Vue.js!'
        },
        methods: {
            reverseMessage: function () {
            this.message = this.message.split('').reverse().join('')
            }
        }
    })
```
### 处理用户输入(表单)
### v-model(input数据的双向绑定)
```javascript
    <div id="app-6">
        <p>{{ message }}</p>
        <input v-model="message">
    </div>
```
```javascript
    var app6 = new Vue({
        el: '#app-6',
        data: {
            message: 'Hello Vue!'
        }
    })
```
## 组件
### 定义全局组件
```javascript
    Vue.component('todo-item', {
        props: ['todo'],//父子传值
        template: '<li>这是个待办项</li>'
    })
```
```javascript
    <ol>
        <!-- 创建一个 todo-item 组件的实例 -->
        <todo-item></todo-item>
    </ol>
```

## 模板字符
### v-bind(绑定数据,简写:)
```javascript
获取数据: 1.在html里使用{{}}来获取data里的数据
         2.在标签里的属性需要使用v-bind
```

# Vue 实例(开始放大招了)

## 创建一个 Vue 根实例
```javascript
var vm = new Vue({
  // 所有的属性和方法都写在这里面
})
```
```javascript
var vm = new Vue({
    //关于数据的属性和方法

    //收来自父组件的数据(可以是数组或对象)
    props: {
        // 检测类型
        height: Number,
        // 检测类型 + 其他验证
        age: {
            type: Number,
            default: 0,
            required: true,
            validator: function (value) {
                return value >= 0
            }
        }
    },
    //数据
    data: function () {
        return { 
            a: 1
        }
    },
    //计算属性(计算属性的结果会被缓存,特别适合使用在数据的运算,如果没有改变,就不需要从新进行运算,都是函数)
    computed: {
        aPlus: {
            get: function () {
                return this.a + 1
            },
            set: function (v) {
                this.a = v - 1
            }
        }
    },
    //方法(一般都是处理事件的函数)
    methods: {
        plus: function () {
            this.a++
        }
    },
    //观察(一般用于监听data中的数据变化后,做一些其他的事情)
    //注意:不要使用箭头函数来定义 watcher 函数,this的指向很混乱
    watch: {
        a: function (val, oldVal) {
            console.log('new: %s, old: %s', val, oldVal)
        }
    },

    //关于DOM的操作的属性和方法

    //绑定元素
    el: '#app',
    name:"name",
    //资源类型
    //局部注册组件(子组件import进来,需要在次声明)
    components: {
			elTable: Table,
			elTableColumn: TableColumn,
	},
    //局部自定义指令(使用新的 v-focus调用)
    directives: {
        focus: {
            // 指令的定义
            inserted: function (el) {
                el.focus()
            }
        }
    },
    //局部自定义过滤器(使用:{{ message | capitalize }})
    filters: {
        capitalize: function (value) {
            if (!value) return ''
                value = value.toString()
                return value.charAt(0).toUpperCase() + value.slice(1)
            }
    }
    //生命周期函数(也叫钩子函数)

    //在实例初始化之后，数据观测 (data observer) 和 event/watcher 事件配置之前被调用
    beforeCreate(){

    },
    //在实例创建完成后被立即调用
    created(){

    },
    //在挂载开始之前被调用
    beforeMount(){

    },
    //el 被新创建的 vm.$el 替换，并挂载到实例上去之后调用
    //注意: mounted 不会承诺所有的子组件也都一起被挂载。如果你希望等到整个视图都渲染完毕，可以用 vm.$nextTick 替换掉 mounted
    mounted(){

    },
    //数据更新时调用，发生在虚拟 DOM 打补丁之前
    beforeUpdate(){

    },
    //由于数据更改导致的虚拟 DOM 重新渲染和打补丁，在这之后会调用
    //注意: updated 不会承诺所有的子组件也都一起被重绘。如果你希望等到整个视图都重绘完毕，可以用 vm.$nextTick 替换掉 updated
    updated(){

    },
    //keep-alive 组件激活时调用
    activated(){

    },
    //keep-alive 组件停用时调用
    deactivated(){

    },
    // 实例销毁之前调用
    beforeDestroy(){

    },
    //Vue 实例销毁后调用
    destroyed(){

    },
    //当捕获一个来自子孙组件的错误时被调用
    errorCaptured(){

    }

})
```
# 再讲周期函数
![avatar](./lifecycle.png)
# 再讲组件
## 全局组件
```javascript
Vue.component('anchored-heading', {
  render: function (createElement) {
    return createElement(
      'h' + this.level,   // tag name 标签名称
    )
  },
    //render函数和template是一样的(两个同时存在render生效)
    //template: '<h>这是个待办项</h>',
  props: {
    level: {
      type: Number,
      required: true
    }
  }
})
```
# 再讲指令
```javascript
v-text
v-html
v-show
v-else
v-once
等等,咱们只讲常用的

```
# 再讲表单
## 修饰符
```javascript
<input v-model.lazy="msg" > //移除input双向绑定,改为chang事件改编数值
<input v-model.number="age" type="number"> //转为数值类型
<input v-model.trim="msg"> //过滤用户输入的首尾空白字符
```
# class(对css的处理)
## Class 与 Style 绑定
### v-bind:class
```javascript
v-bind:class对象语法
<div v-bind:class="{ active: isActive }"></div>
data: {
  isActive: true,
}
渲染为：
<div class="active"></div>
```
```javascript
v-bind:class数组语法
<div v-bind:class="[activeClass, errorClass]"></div>
data: {
  activeClass: 'active',
  errorClass: 'text-danger'
}
渲染为：
<div class="active text-danger"></div>
```
### v-bind:style
```javascript
v-bind:style对象语法
<div v-bind:style="{ color: activeColor, fontSize: fontSize + 'px' }"></div>
data: {
  activeColor: 'red',
  fontSize: 30
}
```
```javascript
v-bind:style数组语法
<div v-bind:style="[baseStyles, overridingStyles]"></div>

当 v-bind:style 使用需要添加浏览器引擎前缀的 CSS 属性时，如 transform，Vue.js 会自动侦测并添加相应的前缀
```
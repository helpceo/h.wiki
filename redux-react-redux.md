# redux
```
Redux 是 JavaScript 状态容器，提供可预测化的状态管理
```
## 简介
```javascript
import { createStore } from 'redux';
function counter(state = 0, action) {  //reducer函数
  switch (action.type) {
    case 'INCREMENT':
        return state + 1;
    case 'DECREMENT':
        return state - 1;
    default:
        return state;
  }
}

// 创建 Redux store 来存放应用的状态。
// API 是 { subscribe, dispatch, getState }。
let store = createStore(counter);

// 可以手动订阅更新，也可以事件绑定到视图层。
store.subscribe(() =>
  console.log(store.getState()) //获取状态数据的
);
//action(函数类型的)
const ADD_ITEM = 'ADD_ITEM'
function add(text){
    return {
        type: ADD_ITEM,
        text:text
  };
}
// 改变内部 state 惟一方法是 dispatch 一个 action。
// action 可以被序列化，用日记记录和储存下来，后期还可以以回放的方式执行
store.dispatch(add('eeee'));
```
## Action(描述函数)

### 对象形式
```javascript
const ADD_TODO = 'ADD_TODO',
{
  type: ADD_TODO,
  text: 'Build my first Redux app'
}
```
### 函数形式(可以额外传递参数)
```javascript
function addTodo(text) {
  return {
    type: ADD_TODO,
    text
  }
}
```

## Reducer(反应函数)

### 概述
```javascript
//reducer函数接收两个参数,一个是状态,一个就是dispatch进去的action,返回的还是纯状态
function counter(state = 0, action) {  
  switch (action.type) {
    case 'INCREMENT':
        return state + 1;
    case 'DECREMENT':
        return state - 1;
    default:
        return state;
  }
}
注意:
    不要直接修改状态(state),可以使用Object.assign(),新建了一个副本合并
```
### 如何处理多个reducer函数?
```javascript
reducer函数中的switch如果过长,显得代码过于冗长

我们可以这样拆分:

function todos(state = [], action) {
  switch (action.type) {
    case ADD_TODO:
      return [
        ...state
      ]
    case TOGGLE_TODO:     
        return todo
    default:
      return state
  }
}

function visibilityFilter(state = SHOW_ALL, action) {
  switch (action.type) {
    case SET_VISIBILITY_FILTER:
      return action.filter
    default:
      return state
  }
}
//汇总函数
function todoApp(state = {}, action) {
  return {
    visibilityFilter: visibilityFilter(state.visibilityFilter, action),
    todos: todos(state.todos, action)
  }
}
```
```javascript
//感觉上面的还是比较麻烦,Redux 提供了 combineReducers() 工具类来做上面类似的事情

import { combineReducers } from 'redux'

const todoApp = combineReducers({
  visibilityFilter,
  todos
})

export default todoApp
```
## Store(管事的)
```javascript
Store 就是把action和reducer联系到一起的对象
维持应用的 state
提供 getState() 方法获取 state
提供 dispatch(action) 方法更新 state
通过 subscribe(listener) 注册监听器


import { createStore } from 'redux'
import todoApp from './reducers'
let store = createStore(todoApp)
store.dispatch(action)
```
## 搭配 React
```javascript
//搭配react就比较坑了,改名字了react-redux
```
### 容器组件和展示组件
```javascript
//开始了,组件被分开了容器组件只管数据(换句话他就是操作redux的),展示组件只管展示,两者需要绑定在一起
```
### 容器组件
```javascript
//redux的所有的东西都是存在容器组件里的
//容器组件就是使用 store.subscribe()从 Redux state 树中读取(订阅到)部分数据，并通过 props 来把这些数据提供给要渲染的组件

import { connect } from 'react-redux'

function mapStateToProps(state) { //这个函数来指定如何把当前 Redux store state 映射到展示组件的 props 中
  return {
    user: state.user
  };
}

function mapDispatchToProps(dispatch) { //分发 action
  return {
    onTodoClick: id => {
      dispatch(toggleTodo(id))
    }
  }
}

export default connect(mapStateToProps, mapDispatchToProps)(Login); //把容器组件和Login展示组件连接起来
```
## 中间件applyMiddleware()
```javascript
//ReduxThunk 中间件的插件,applyMiddleware()提供中间通道的数据过滤
const {createStore, applyMiddleware} = Redux;

const store = createStore(counter, applyMiddleware(ReduxThunk.default));
```
## 异步action
```javascript
//有了上面的中间件,我们就可以实现异步的action了
//原来的store.dispatch方法只能接收一个普通的action对象或者函数作为参数，当我们加入了ReduxThunk这个中间件之后，store.dispatch还可以接收一个方法作为参数，这个方法会接收到两个参数，第一个是dispatch，等同于store.dispatch，第二个是getState，等同于store.getState

store.dispatch((dispatch, getState) => dispatch({type: 'INCREASE'}));

```
## 写在后面

### 怎么传入Store到项目
```javascript
import React from 'react'
import { render } from 'react-dom'
import { Provider } from 'react-redux'
import { createStore } from 'redux'

let store = createStore(todoApp)

render(
  <Provider store={store}> //<Provider>可以让所有容器组件都可以访问 store
    <App />
  </Provider>,
  document.getElementById('root')
)
```
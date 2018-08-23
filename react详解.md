# react

## 初见
```javascript
import React, { Component } from 'react';
import ReactDOM from 'react-dom';

ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```
## 组件
### 第一种(函数写法)
```javascript
    function Welcome(props) {
        return <h1>Hello, {props.name}</h1>;
    }
```
### 第二种(类的写法)
```javascript
    class Welcome extends Component {
        construct(props){
            super(props)
        },
        render() {
            return <h1>Hello, {this.props.name}</h1>;
        }
    }
```
## 状态state
```javascript
 class Welcome extends Component {
        constructor(props){
            super(props);
            this.state = { //状态存储的地方,当前类自己维护自己的状态

            }
        }
        click = ()=>{
            this.setState({ //对自己的状态的显示更改,this.setState()的合并是一种浅合并,深合并需要调用Object.assign()

        })
        chang = ()=>{
            this.setState((prevState, props) => ({ //异步更新状态,需要传入的是函数形式,prevState表示先前的状态,props更新后的状态
                counter: prevState.counter + props.increment
            }));
        }
        render() {
            return <h1>Hello, {this.props.name},{this.state}</h1>; //状态的调用
        }
    }
```
## 周期函数
```javascript
class Clock extends React.Component {
    constructor(props) {
        super(props);
        this.state = {

        };
    }
    //创建阶段
    //设置默认的props
    getDefaultProps(){

    }
    //在使用es6的class语法时是没有这个钩子函数的，可以直接在constructor中定义this.state。此时可以访问this.props
    getInitialState(){

    }
    //组件初始化时只调用，以后组件更新不调用，整个生命周期只调用一次，此时可以修改state
    componentWillMount(){

    }
    //react最重要的步骤，创建虚拟dom，进行diff算法，更新dom树都在此进行
    render() {
        return (
        <div>
            <h1>Hello, world!</h1>
        </div>
        );
    }
    //组件渲染之后调用，只调用一次
    componentDidMount() {

    }
    //运行阶段会多次执行
    //组件初始化时不调用，组件接受新的props时调用
    componentWillReceiveProps(nextProps){

    }
    //组件接受新的state或者props时调用
    shouldComponentUpdate(nextProps, nextState){

    }
    //组件初始化时不调用，只有在组件将要更新时才调用
    componentWillUpdata(nextProps, nextState){

    }
    //组件渲染
    render(){

    }
    //组件初始化时不调用，组件更新完成后调用
    componentDidUpdate(){

    }
    //组件将要卸载时调用
    componentWillUnmount() {

    }
}
```
![avatar](./liftstyle.jpg)
## 条件判断
```javascript
react 还是使用if else 进行判断
```
## 列表循环
```javascript
react使用的是数组的map方法进行判断的
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map((number) => number * 2);
```
## 模板
```javascript
react统一使用{}
```
## 组件事件
```javascript
// 通过React事件机制 onClick 绑定
// JS原生方式绑定（通过 ref 获取元素）
<input type="button" value="事件"
  onClick={this.handle}
  onMouseEnter={this.handleMouseEnter}
/>
<input ref={ input => this.txtInput = input } type="button" value="我是豆豆" />
```
### 事件绑定中的this
```javascript
// 通过 bind 绑定
// 通过箭头函数绑定

// 无参数
this.handleBtnClick.bind(this)
// 也可以写在构造函数里
constructor() {
  super()
  this.handleBtnClick = this.handleBtnClick.bind(this)
}
// 有参数
this.handleBtnClick.bind(this, 'abc')
```
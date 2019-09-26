### 此wiki用以记录react开发过程～
### Day1 . 
1. 使用create-react-app 创建react项目，并删除初始化配置：serviceWrok.js, App.css等
2. 创建components目录用于存放组件
3. 关于react组件化
  * 展示型组件
  * 功能型组件
4. css库的选择：这里用了bootstrap4的css库，使用npm方式安装，import 'bootstrap/dist/css/bootstrap.min.css' 引入。
5. icon选择：react-ionicon 2.1.6

### Day2
组件封装-封装一个用于数据展示的组件，该组件提供删除和编辑方法.  
````
import React from 'react';
import Ionicon from 'react-ionicons';
import PropTypes from 'prop-types';
// 因为没涉及数据的state和生命周期，所以使用的是函数式组件
const PriceList = ({items, onModifyItem, onDeleteItem}) => {
  return (
    <ul className='list-group'>
      {items.map(item => {
        return (   
        <li className='list-group-item d-flex justify-content-between p-3 align-content-center'>
          <p>
            <Ionicon className='p-2 rounded' fontSize='30px' style={{background:'#007bff'}} color={'#fff'} icon={item.category.icon}/>
          </p>
          <span className=''>{item.title}</span>
          <span>{item.category.type === 'income' ? '+' : '-'}{item.price}</span>
          <span>{item.date}</span>
          <div className='d-flex'>
            <p onClick={() => {onModifyItem(item)}} className='p-1'>
              <Ionicon className='rounded-circle p-1' fontSize='30px' style={{background:'#007bff'}} color={'#fff'} icon={'ios-create-outline'}/>
            </p>
            <p onClick={() => {onDeleteItem(item)}} className='p-1'>
              <Ionicon className='rounded-circle p-1' fontSize='30px' style={{background:'#dc3545'}} color={'#fff'} icon={'ios-trash-outline'}/>
            </p>
          </div>
        </li>)
      })}
    </ul>
  );
};
// propsType用于验证props，ts interface的思想
PriceList.propTypes = {
  items:PropTypes.array.isRequired,
  onDeleteItem: PropTypes.func.isRequired,
  onModifyItem: PropTypes.func.isRequired
};
// 用于提供默认值，个人局觉得react组件的props校验没有vue简洁
PriceList.defaultProps = {
  onDeleteItem: () => {},
  onModifyItem: () => {}
};
export default PriceList;
````
### Day3
1. 将收入支出封装成组件
2. 添加PropsType类型检查及默认类型
3. 添加行内样式  
````
import React from 'react';
import PropTypes from 'prop-types';
const TotalPrice = ({income, outcome}) => {
  return (
    <div className='d-flex justify-content-between align-items-center p-3 m-1' 
          style={{width: '250px',height: '80px',background: '#000', color: '#fff'}}>
        <span><label>收入</label><span className='ml-1'>{income}</span></span>
        <span><label>支出</label><span className='ml-1'>{outcome}</span></span>
    </div>
  );
};
TotalPrice.propTypes = {
  income: PropTypes.number.isRequired,
  outcome: PropTypes.number.isRequired
};
TotalPrice.defaultProps = {
  income: 0,
  outcome: 0
};
export default TotalPrice;
````
### Day4 . 
简单月份选择组件的制作  
* 下拉选择框+日期选择面板
* 通过props传入两个年月
* 组件内部维护状态
* 通过回调函数传出日期
````
class MonthPicker extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      isShow: false,
      selectedYear: this.props.year,
      selectedMonth: this.props.month
    };
    this.togglePicker = this.togglePicker.bind(this);
    this.selectYear = this.selectYear.bind(this);
    this.selectMonth = this.selectMonth.bind(this);
  }
  togglePicker(e){
    e.preventDefault();
    this.setState({
      isShow: !this.state.isShow
    });
  };
  activeClass(current, val) {
    return current === val ? 'dropdown-item active' : 'dropdown-item';
  }
  selectYear(e, year) {
    e.preventDefault();
    this.setState({
      selectedYear: year
    });
  }
  selectMonth(e, month) {
    e.preventDefault();
    this.setState({
      selectedMonth: month,
      isShow: false
    });
  }
  componentDidMount() {
    const dom = ReactDOM.findDOMNode(this);
    document.addEventListener('click', (e) => {
      // if (!dom.is(e.target) && dom.has(e.target).length === 0) {
      //   alert('点击空白处');
      // }
    });
    // dom.addEventListener('click', (e) => {
    //   console.log(e);
    // });
  }
  render() {
    // let { year , month } = this.props;
    let { isShow, selectedYear, selectedMonth} = this.state;
    let monthRange = range(1 ,12);
    let yearRange = range(-4, 8).map(item => {
      return 2019 + item;
    });
    return (
      <div className='dropdown month-picker-component'>
        <button 
          className="btn dropdown-toggle btn-primary" 
          type='button'
          onClick={this.togglePicker}
          >
          {`${selectedYear}-${padLeft(selectedMonth)}`}
        </button>
       <div className='d-flex m-3 text-center'>
        <div className='col-6 border-right'>
            {isShow && 
              <div>
                {yearRange.map((item, index) => {
                    return <p key={index}>
                      <a href='/' 
                        className={this.activeClass(item, selectedYear)}
                        onClick={(e) => {this.selectYear(e, item)}}
                      >{padLeft(item)} 年</a>
                    </p>
                  })}
              </div>
            }
          </div>
          <div className='col-6'>
            {isShow && 
                <div>
                  {monthRange.map((item, index) => {
                    return <p key={index}>
                      <a 
                        href='/' 
                        className={this.activeClass(item, selectedMonth)}
                        onClick={(e) => {this.selectMonth(e, item)}}
                        >{padLeft(item)} 月</a></p>
                  })}
                </div>
              }
          </div>
       </div>
      </div>
    );
  };
};
````
### Day5 
新建Home.js用于组合所有的组件，并对各个子组件做状态提升。  
### Day6    
组件测试： jest测试框架与Enzyme的使用。  
1. 安装Enzyme的依赖
2. 新建setupTests.js 用于关联create-react-app与jest  
````
// create-react-app 会自动检索该文件，并与jest关联
import {configure} from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';
configure({adapter: new Adapter()});
````

### Day7   
新建PriceList的测试用例  
1. 测试内容条目是否正确渲染  
2. 测试icon是否正确渲染  
3. 测试点击事件是否发生  
Enzyme的api类似Jq，因此按jq的思路去写就行  
````
import React from 'react';
import {shallow} from 'enzyme';
import PriceList from '../PriceList';
import {items} from '../../container/Home';
import Ionicon from 'react-ionicons';
const props = {
  items: items,
  onDeleteItem: jest.fn(), // 模拟点击事件
  onModifyItem: jest.fn()
};

let wrapper;
describe('test priceList component', () => {
  // 可以等待异步动作完成再触发
  beforeEach(() => {
    wrapper = shallow(<PriceList {...props}/>);
  });
  // snapshot
  it('should render the component to snapshots', () => {
    expect(wrapper).toMatchSnapshot();
  });
  // 内容条目是否正确渲染
  it('should render the right list items', () => {
    expect(wrapper.find('.list-group-item').length).toEqual(props.items.length);
  });
  // 图标是否正确渲染
  it('should render the right ionicon', () => {
    let icon = wrapper.find('.list-group-item').first().find(Ionicon);
    expect(icon.first().props().icon).toEqual(props.items[0].category['icon']);
  });
  // 事件是否正确触发
  it('should trigger the right click event', () => {
    const firstItem = wrapper.find('.list-group-item').first();
    firstItem.find('.operate').find('p').first().simulate('click');
    expect(props.onModifyItem).toHaveBeenCalledWith(props.items[0]);
  });
});
````
### Day8  
如何在react中使用ref组件？  
这里以实现MonthPicker组件添加点击空白关闭下拉框为例。  
首先，获取ref有两种方式：使用回调函数获取ref和官方提供的api React.createRef();  
不同的是 React.createRef() 返回一个对象里面有个current字段包含当前dom节点，而回调函数直接返回dom节点  
ref同样可以添加到组件上，但仅支持类组件  
实例代码如下:   
````
// js 部分
componentDidMount() {
    document.addEventListener('click', this.handleClick);
  }
  componentWillUnmount() {
    document.removeEventListener('click');
  }
  handleClick = (e) => {
    if (this.node.contains(e.target)) return
    this.setState({
      isShow: false
    });
  }
// dom部分
 <div className='dropdown month-picker-component' ref={(ref) => {this.node = ref}}>
   .....
 </div>
````
### Day9  
使用TDD的开发方式开发组件。  
即测试驱动开发，是敏捷开发中的一项核心实践和技术，也是一种设计方法论。  
首先需要创建测试用例，然后根据测试用例编写功能组件。这种开发方式有利于之后的项目测试与维护。但实际情况是，大多数公司并没有一个规范的软件开发流程，能给的开发时间又少，需求变更频繁，所以对于没有足够经验的开发来说，反而会加重工作负担，不利于项目的进行。代码部分与之前开发的大同小异，这里就不贴了。今天主要想介绍的就是TDD，TDD的优缺点以及TDD的开发方式
### Day10  
使用children重构TabView组件。  
之前写过TabView组件用于选项卡的切换，但是因为把tab封装进了组件里，导致扩展性不强，这里用children重构了一下。  
children即 this.props.children 它表示组件的所有子节点。React 提供一个工具方法 React.Children 来处理 this.props.children  我们可以用 React.Children.map 来遍历子节点，而不用担心 this.props.children 的数据类型是 undefined 还是 object  
````
import React from 'react';

export class Tabs extends React.Component{
  constructor(props){
    super(props);
    this.state = {
      activeIndex: props.activeIndex
    };
  }
  tabChange = (e, index) => {
    e.preventDefault();
    this.setState({
      activeIndex: index
    });
    this.props.onTabChange(index);
  }
  render() {
    let {children} = this.props;
    let {activeIndex} = this.state;
    return(
    <div>
      <ul className="nav nav-tabs">
       {
          React.Children.map(children, (item, index) => {
            const activeClass = activeIndex === index ? 'nav-link active' : 'nav-link';
            return (
              <li className='nav-item'>
                <a className={activeClass} href='#' onClick={(e) => {this.tabChange(e,index)}}>{item}</a>
              </li>
            )
          })
       }
      </ul>
    </div>);
  }
};

export const Tab = ({children}) => {
  return (
    <React.Fragment>
      {children}
    </React.Fragment>
  )
};
````
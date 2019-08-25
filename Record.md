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
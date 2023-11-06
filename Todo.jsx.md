```javascript
1 import React from 'react';
2 import { FaRegTrashAlt } from 'react-icons/fa';
3
4 const style = {
5  li: `flex justify-between bg-slate-200 p-4 my-2 capitalize`,
6  liComplete: `flex justify-between bg-slate-400 p-4 my-2 capitalize`,
7  row: `flex`,
8  text: `ml-2 cursor-pointer`,
9  textComplete: `ml-2 cursor-pointer line-through`,
10  button: `cursor-pointer flex items-center`,
11 };
12
13 const Todo = ({ todo, toggleComplete, deleteTodo }) => {
14  return (
15    <li className={todo.completed ? style.liComplete : style.li}>
16      <div className={style.row}>
17        <input onChange={() => toggleComplete(todo)} type='checkbox' checked={todo.completed ? 'checked' : ''} />
18        <p onClick={() => toggleComplete(todo)} className={todo.completed ? style.textComplete : style.text}>
19          {todo.text}
20        </p>
21      </div>
22      <button onClick={() => deleteTodo(todo.id)}>{<FaRegTrashAlt />}</button>
23    </li>
24  );
25 };
26
27 export default Todo;
```
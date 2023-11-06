* Line 1: Imports React, useState, and useEffect are imported from the 'react' library.
* Line 2: `AiOutlinePlus` is imported from the 'react-icons/ai' library. This component represents a plus icon.
* Line 3: Imported from a local file, presumably representing a React component for individual todo items.
* Line 4: Imported from a local 'firebase' file.
* Line 5 - 13: Imports from the 'Firestore'
    - `query`: Used to create queries to retrieve specific data from a Firestore collection.
    - `collection`: Represents a Firestore collection where documents are stored. It's used to reference a specific collection.
    - `onSnapshot`: Allows you to set up real-time listeners to monitor changes in Firestore data, like additions, updates, or deletions.
    - `updateDoc`: Used to update the contents of an existing Firestore document.
    - `doc`: Represents a reference to a specific Firestore document by its ID.
    - `addDoc`: Enables the addition of new documents to a Firestore collection.
    - `deleteDoc`: Used to delete a specific Firestore document.
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
```javascript
1 import React, { useState, useEffect } from 'react';
2 import { AiOutlinePlus } from 'react-icons/ai';
3 import Todo from './Todo';
4 import { db } from './firebase';
5 import {
6  query,
7  collection,
8  onSnapshot,
9  updateDoc,
10  doc,
11  addDoc,
12  deleteDoc,
13 } from 'firebase/firestore';
14
15 const style = {
16  bg: `h-screen w-screen p-4 bg-gradient-to-r from-[#2F80ED] to-17[#1CB5E0]`,
18  container: `bg-slate-100 max-w-[500px] w-full m-auto rounded-md 19 shadow-xl p-4`,
20  heading: `text-3xl font-bold text-center text-gray-800 p-2`,
21  form: `flex justify-between`,
22  input: `border p-2 w-full text-xl`,
23  button: `border p-4 ml-2 bg-purple-500 text-slate-100`,
24  count: `text-center p-2`,
25 };
26
27 function App() {
28  const [todos, setTodos] = useState([]);
29  const [input, setInput] = useState('');
30
31  // Create todo
32  const createTodo = async (e) => {
33    e.preventDefault(e);
34    if (input === '') {
35      alert('Please enter a valid todo');
36      return;
37    }
38    await addDoc(collection(db, 'todos'), {
39      text: input,
40      completed: false,
41    });
42    setInput('');
43  };
44
45  // Read todo from firebase
46  useEffect(() => {
47    const q = query(collection(db, 'todos'));
48    const unsubscribe = onSnapshot(q, (querySnapshot) => {
49      let todosArr = [];
50      querySnapshot.forEach((doc) => {
51        todosArr.push({ ...doc.data(), id: doc.id });
52      });
53      setTodos(todosArr);
54    });
55    return () => unsubscribe();
56  }, []);
57
58  // Update todo in firebase
59  const toggleComplete = async (todo) => {
60    await updateDoc(doc(db, 'todos', todo.id), {
61      completed: !todo.completed,
62    });
63  };
64
65  // Delete todo
66  const deleteTodo = async (id) => {
67    await deleteDoc(doc(db, 'todos', id));
68  };
69
70  return (
71    <div className={style.bg}>
72      <div className={style.container}>
73        <h3 className={style.heading}>Todo App</h3>
74        <form onSubmit={createTodo} className={style.form}>
75          <input
76            value={input}
77            onChange={(e) => setInput(e.target.value)}
78            className={style.input}
79            type='text'
80            placeholder='Add Todo'
81          />
82          <button className={style.button}>
83            <AiOutlinePlus size={30} />
84          </button>
85        </form>
86        <ul>
87          {todos.map((todo, index) => (
88            <Todo
89              key={index}
90              todo={todo}
91              toggleComplete={toggleComplete}
92              deleteTodo={deleteTodo}
93            />
94          ))}
95        </ul>
96        {todos.length < 1 ? null : (
97          <p className={style.count}>{`You have ${todos.length} 98todos`}</p>
99        )}
100      </div>
101    </div>
102  );
103 }
104
105 export default App;
```
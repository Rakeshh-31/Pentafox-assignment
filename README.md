//1. Optimize the Waterfall
async function getUsers(userIds){
    const promises=userIds.map(id=>
    fetch(`/users/${id}`).then(res=>res.json())
    );
    return Promise.all(promises);
}

//2.The rescursive Tree
  
//3.Reduce to Object
function countorderbystatus(orders){
    return orders.reduce((acc,order)=>{
        acc[order.status]=(acc[order.status]||0)
        return acc;
    },{});
}

//4. Fix the Stale Alert



//5.Stop the Infinite Loop
function UserProfile({ userId }) {
const [user, setUser] = useState(null);
const fetchUser =useCallback(async()=>{
    const res=await fetch(`/api/users/${userId}`);
    setUser(await res.json());
},[fetchUser]);
return <div>{user?.name}</div>;
}


//6. Implement a Debounced Hook
function usedebounce(value,delay){
    const [debouncevalue,setdebouncevalue]=useState(value);
    useEffect(()=>{
        const timer=setTimeout(()=>{
            setdebouncevalue(value);
        },delay);
        
        return ()=>clearTimeout(timer);
    },[value,delay]);
    return debounceValue;
}


//7. Prevent the Race Condition

  useEffect(() => {
let ignore = false; 
fetch(`/search?q=${query}`)
.then(res => res.json())
.then(data => {
// TODO: Add check here
if(!ignore){
    setResults(data);
}

});
// TODO: Add cleanup function here
return()=>{
    ignore=true;
}
}, [query]);


//8.The "index as Key" Bug 

function App()
{
    const[todos,settodos]=useState([
        {id:1,text:"Walk dog"},
        {id:2,text:"Buy milk"}
        ]);
    const removetodo=(id)=>{
        settodos(todos.filter(todo=>todo.id!==id));
    };
return (
    <ul>
    {todos.map(todo=>{
        return <li key={todo.id}>
        <input defaultValue={todo.text}/>
        <button onClick={()=>removetodo(todo.id)}>
        delete
        </button>
        </li>
    })}
    </ul>
);
        
}










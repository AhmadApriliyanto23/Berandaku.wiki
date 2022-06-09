`const data1 = [{"id":1,"name":"Juan"},{"id":2,"name":"Aggora"},{"id":3,"name":"Vincent"}]`

`const data2 = [{"id":1,"name":"Juan"},{"id":2,"name":"Aggora"},{"id":3,"name":"Vincent"},{"id":4,"name":"Amanda"},{"id":5,"name":"Rigby"}]`

//Find same data
`const resultSameData = data1.filter((obj1)=>{return data2.some((obj2)=>{ return obj1.id==obj2.id})});`
//console result
`[{"id":1,"name":"Juan"},{"id":2,"name":"Aggora"},{"id":3,"name":"Vincent"}]`

//Find different data
`const resultSameData = data1.filter((obj1)=>{return !data2.some((obj2)=>{ return obj1.id==obj2.id})});`
//console result
`[{"id":4,"name":"Amanda"},{"id":5,"name":"Rigby"}]`

Attention to the code of `..return data2.some..` and `.. return !data2.some..`.<br>
sign "!" used to separate data that does not exist between 2 arrays
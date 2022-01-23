before data `data = [
{'id':1,'code':'a01','name':'shoes'},
{'id':2,'code':'a02','name':'tshirt'},
{'id':3,'code':'a03','name':'polo'},
{'id':4,'code':'a04','name':'pants'}
]`<br>
final data `data = [
{'id':4,'code':'a04','name':'pants'}
{'id':3,'code':'a03','name':'polo'},
{'id':2,'code':'a02','name':'tshirt'},
{'id':1,'code':'a01','name':'shoes'},
]`<br>

firstly declare function<br>
`function sortByProperty(property){  
    return function(a,b){  
       if(a[property] > b[property])  
          return 1; 
       else if(a[property] < b[property]) 
          return -1; 
   
      return 0;  
    }  
}`

and then call function<br>
`data.sort(sortByProperty("id"))`
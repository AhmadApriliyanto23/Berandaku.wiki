`let grid = $("#gridLogKinerja").data("kendoGrid");`<br>
`if(grid){  `<br>
     `grid.setOptions($scope.mainGridOption);`<br>
`}`<br>

why use $scope, because when I work using angularjs 2014-2017, you can change it with variables according to the language used.
`$scope.mainGridOption` in it there are custom columns check kendo documentation [Kendo UI](https://docs.telerik.com/kendo-ui/api/javascript/ui/grid/configuration/columns)

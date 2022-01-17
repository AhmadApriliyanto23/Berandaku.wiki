short way if you want to eliminate the same data in one json data array with javascript, check this
`const uniqueData = [...new Map(data.map(item => [item.id, item])).values()]`
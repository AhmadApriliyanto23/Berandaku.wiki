#PREPARE
put the your json file in the storage\app\public folder

#CONTROLLER
//use
`use Illuminate\Support\Facades\Storage;`

//script in function
`$path = Storage::get('public\json\jsondata.json'); // call file json`
`$data = json_decode($path,true); //decode file json`

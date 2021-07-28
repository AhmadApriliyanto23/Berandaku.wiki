#PREPARE<br>
put the your json file in the storage\app\public folder

#CONTROLLER<br>
//use
`use Illuminate\Support\Facades\Storage;`

//script in function<br>
`$path = Storage::get('public\json\jsondata.json'); // call file json`<br>
`$data = json_decode($path,true); //decode file json`

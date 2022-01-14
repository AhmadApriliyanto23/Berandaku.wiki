hello everyone, this is my first time making this wiki to share a little trick in the laravel 8 framework environment, of course laravel 8 has shown improvements from version 7 and below.

My first discussion is about how to send more than one file via an HTTP Client Guzzle 7.3.

1. in controller please use http client library 
`<?php

namespace App\Http\Controllers\DataInput;

.......
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http; //this is libary
.....
`
2. if you send to endpoint with header or token please declare it first
   `$response = Http::withHeaders([
         'X-First' => 'foo',
         'X-Second' => 'bar'
    ]);`
  _this is example withHeaders_ next
  `foreach($request->file('file') as $file)
  {
      $response = $response->attach('file[]',file_get_contents($file),$file->getClientOriginalName());
   }`
  looked this is loop file upload array by client side and you send aggain to endpoint with array `file[]`, ok next
  `$response = $response->post('http://example.com/users',[
    'name' => 'Taylor',
  ]);`
  in that line it will send like post data on the laravel documentation, please discuss if you have any questions, thank you
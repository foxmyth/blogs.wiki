**Storage를 사용하여 File upload**

~~~
Storage를 사용하여 file upload를 사용하면 저장되는 파일의 위치는 storage/app 아래이다.
Storage폴더는 private이므로 image 태그 사용할 경우 특별한 처리가 필요하다.

path가 감지되었을 경우, router를 이용하여 파일을 취득하는 방법이다.

Route::get('profiles/{image}', function($image) {
	$path = storage_path().'/app/profiles/'.$image;
	
	$file = Storage::get('profiles/'.$image);
	$mimetype = Storage::mimeType('profiles/'.$image);

	return response($file, 200)->header('Content-Type', $mimetype);
});

<img src="profiles/00001.png" />
~~~


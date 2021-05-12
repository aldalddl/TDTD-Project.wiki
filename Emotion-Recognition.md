Emotion Recognition is used to analyze the user's facial expressions and to inform the user that if the sadness or anxiety value exceeds the standard, have to use our solution.
<br/>

## Introduction
1. App analyze emotions through facial expressions by taking pictures with their cell phone's front camera.

2. App will use an `AsyncTask` and the Microsoft Face API to detect the faces in an image and get information about facial attributes such as age, gender, emotions
<br/>

## Requirements
**1. Azure API Key must be entered as required.**

```c
  @Override
            protected void onPostExecute(Face[] faces) {
                pd.dismiss();
                Intent intent = new Intent(getApplicationContext(), ResultActivity.class);
                Gson gson = new Gson();
                String data = gson.toJson(faces);
                if (faces == null || faces.length == 0) {
                    makeToast("No faces detected. You may not have added the API Key or try retaking the picture.");
                } else {
                    intent.putExtra("list_faces", data);
                    ByteArrayOutputStream stream = new ByteArrayOutputStream();
                    mBitmap.compress(Bitmap.CompressFormat.PNG, 100, stream);
                    byte[] byteArray = stream.toByteArray();

                    intent.putExtra("image", byteArray);
                    startActivity(intent);
                }

            }
        };
        detectTask.execute(inputStream);
    }
```
**2. App need access to the user's cell phone camera.**

```c
  if (ContextCompat.checkSelfPermission(getApplicationContext(), Manifest.permission.CAMERA) != PackageManager.PERMISSION_GRANTED) {
                    ActivityCompat.requestPermissions(FaceRecognitionAcitivity.this, new String[]{Manifest.permission.CAMERA, Manifest.permission.WRITE_EXTERNAL_STORAGE}, 0);
                } else {

                    if (checkSelfPermission(Manifest.permission.WRITE_EXTERNAL_STORAGE)
                            == PackageManager.PERMISSION_GRANTED) { // contents }
                    else { // contents }
```

<br/>

## Procedure

![ㅇ](https://user-images.githubusercontent.com/47246760/117932690-a2c20a00-b33b-11eb-8286-91f5c1e539c2.png)
<br/>

## Result

If the anxiety index is higher than the standard, a message indicates that consultation is needed.


![스크린샷 2021-05-12 오후 3 40 26](https://user-images.githubusercontent.com/47246760/117932780-c2593280-b33b-11eb-8c49-48ea4fe11b09.png)
![결과 오후 3 40 26](https://user-images.githubusercontent.com/47246760/117932786-c38a5f80-b33b-11eb-95f6-03a359174aef.png)



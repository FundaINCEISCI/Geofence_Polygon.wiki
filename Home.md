# **1.GİRİŞ**
Bu çalışma kapsamında da geofencing kullanılarak güvenli bölge tasarlanmıştır. Çalışmaya göre gps haritası üzerinde dört nokta belirlenerek polygon alanı oluşturulur.Hareket eden konum üzerinde cihaz bu alan içerisine girdiğinde program otomatik olarak istenilen kişiye mesaj göndermektedir.
# **2.DONANIM**
Android Cihazlar

Android Studio AVD Manager
# **3.YAZILIM**
Bu çalışma GPS GUI kullanılarak Android Studio ortamında geliştirilmiştir. Elde edilen konum verileri ile güvenli bölge oluşturulmuştur.  Çalışmada gerçek zamanlı konum verileri kullanılmıştır. Uygulama üzerinde koordinatlar arası mesafe hesabı yapılmış ve polygonun içine girilip girilmediği veya dışına çıkıp çıkılmadığı kontrol edilmiştir.
Uygulamayı çalıştırmak için Android Studio programını kullanabilirsiniz.

https://developer.android.com/studio/?gclid=CjwKCAiAmNbwBRBOEiwAqcwwpcP9VA8ReWUW7uMpIWvx-HowWJpjiTJu3TSznYXm03VwxQaF2t4jUhoCwCEQAvD_BwE

GPS GUI ve Java kütüphanelerinin kullanılabilmesi için Android Studio - > File ->Project Structure ->Depencencies bölümünde aşağıdaki kütüphanelerin implement edilmesi gerekmektedir.

implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'androidx.appcompat:appcompat:1.1.0'
    implementation 'com.google.android.gms:play-services-maps:17.0.0'
    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'androidx.test.ext:junit:1.1.1'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.2.0'
    implementation 'com.google.android.material:material:1.0.0'
    implementation "com.android.support:design:${var}"
    implementation 'com.google.android.gms:play-services-location:17.0.0'

Uygulama çalıştırıldığında aşağıdaki kod bölümüne istenilen numaranın yazılması gerekmektedir.

 String number = "XXXXXXX";  // The number on which you want to send SMSstartActivity(new 
 Intent(Intent.ACTION_VIEW, Uri.fromParts("sms", number, null)));

# **4.REFERANSLAR**

https://github.com/googlemaps/android-samples/blob/master/ApiDemos/java/app/src/main/java/com/example/mapdemo/PolygonDemoActivity.java
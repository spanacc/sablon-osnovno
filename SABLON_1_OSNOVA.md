# SABLON 1 – OSNOVA (uvek ovo koristiš)
# Room + Retrofit + Senzori + Kamera + GPS + SharedPreferences + Kontakti + Notifikacije

# BRZA REFERENCA
# "prvi"          → MIN, ASC, getFirst(), deleteFirst()
# "poslednji"     → MAX, DESC, getLast(), deleteLast()
# "GPS"           → GPS_PROVIDER
# "network"       → NETWORK_PROVIDER
# "akcelerometar" → TYPE_ACCELEROMETER,        axX axY axZ
# "linearni"      → TYPE_LINEAR_ACCELERATION,  laX laY laZ
# "žiroskop"      → TYPE_GYROSCOPE,            gyX gyY gyZ
# "magnetno"      → TYPE_MAGNETIC_FIELD,       mgX mgY mgZ
# "proximity"     → TYPE_PROXIMITY,            prX
# broj (npr. 7)   → Math.min(7, svi.size())
# tekst notif.    → prepiši iz zadatka
# ključ prefs     → prepiši iz zadatka
# "prvi kontakt"  → "ASC"
# "poslednji"     → "DESC"

═══════════════════════════════════════
FAJL 1 – build.gradle
═══════════════════════════════════════

```groovy
plugins {
    id 'com.android.application'
}

android {
    namespace 'com.example.kolokvijum2'  // ← MENJAJ: naziv paketa
    compileSdk 34

    defaultConfig {
        applicationId "com.example.kolokvijum2"  // ← MENJAJ: naziv paketa
        minSdk 30
        targetSdk 34
        versionCode 1
        versionName "1.0"
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_11
        targetCompatibility JavaVersion.VERSION_11
    }

    buildTypes {
        release {
            minifyEnabled false
        }
    }
}

dependencies {
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.9.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    implementation 'androidx.room:room-runtime:2.5.2'
    annotationProcessor 'androidx.room:room-compiler:2.5.2'
    implementation 'com.squareup.retrofit2:retrofit:2.9.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
}
```

═══════════════════════════════════════
FAJL 2 – AndroidManifest.xml
═══════════════════════════════════════

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Ostavi samo one koje zadatak traži -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.READ_CONTACTS" />

    <uses-feature android:name="android.hardware.camera" android:required="false" />

    <application
        android:name=".MyApp"
        android:allowBackup="true"
        android:label="@string/app_name"
        android:theme="@style/Theme.AppCompat.Light">

        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!-- ← MENJAJ: com.example.kolokvijum2 → tvoj naziv paketa -->
        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="com.example.kolokvijum2.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/file_paths" />
        </provider>

    </application>
</manifest>
```

═══════════════════════════════════════
FAJL 3 – res/xml/file_paths.xml
Desni klik res → New → Android Resource Directory → xml
Desni klik xml → New → XML Resource File → file_paths
═══════════════════════════════════════

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <external-files-path name="my_images" path="Pictures/" />
</paths>
```

═══════════════════════════════════════
FAJL 4 – activity_main.xml
═══════════════════════════════════════

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <TextView
            android:id="@+id/tvLokacija"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Lokacija..."
            android:textSize="16sp"
            android:layout_marginBottom="16dp"/>

        <ImageButton
            android:id="@+id/ibKamera"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:src="@android:drawable/ic_menu_camera"
            android:layout_marginBottom="16dp"/>

        <ImageView
            android:id="@+id/ivFoto"
            android:layout_width="match_parent"
            android:layout_height="200dp"
            android:scaleType="centerCrop"
            android:background="#EEEEEE"
            android:layout_marginBottom="16dp"/>

        <Switch
            android:id="@+id/switchPosts"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Učitaj"
            android:layout_marginBottom="16dp"/>

        <Button
            android:id="@+id/btnAkcija"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Dugme"/>

    </LinearLayout>
</ScrollView>
```

═══════════════════════════════════════
FAJL 5 – Post.java (← MENJAJ naziv klase)
New → Java Class → Post
═══════════════════════════════════════

```java
package com.example.kolokvijum2; // ← MENJAJ

import androidx.room.Entity;
import androidx.room.PrimaryKey;

@Entity(tableName = "posts") // ← MENJAJ: naziv tabele
public class Post {

    @PrimaryKey(autoGenerate = true)
    public int dbId;

    // ← MENJAJ: polja prema zadatku
    public int id;
    public String title;
    public String body;
    public int userId;
}
```

═══════════════════════════════════════
FAJL 6 – PostDao.java (← MENJAJ naziv)
New → Java Class → Interface → PostDao
═══════════════════════════════════════

```java
package com.example.kolokvijum2; // ← MENJAJ

import androidx.room.Dao;
import androidx.room.Insert;
import androidx.room.Query;
import java.util.List;

@Dao
public interface PostDao { // ← MENJAJ naziv

    @Insert
    void insertAll(List<Post> posts); // ← MENJAJ: Post → tvoja klasa

    @Insert
    void insert(Post post); // ← MENJAJ: Post → tvoja klasa

    // ← MENJAJ: "posts" → naziv tvoje tabele u svim @Query
    @Query("SELECT * FROM posts")
    List<Post> getAll(); // ← MENJAJ: Post → tvoja klasa

    // "prvi" u zadatku → MIN
    @Query("SELECT * FROM posts WHERE dbId = (SELECT MIN(dbId) FROM posts)")
    Post getFirst(); // ← MENJAJ: Post → tvoja klasa

    // "poslednji" u zadatku → MAX
    @Query("SELECT * FROM posts WHERE dbId = (SELECT MAX(dbId) FROM posts)")
    Post getLast(); // ← MENJAJ: Post → tvoja klasa

    // "briši prvog" → MIN
    @Query("DELETE FROM posts WHERE dbId = (SELECT MIN(dbId) FROM posts)")
    void deleteFirst();

    // "briši poslednjeg" → MAX
    @Query("DELETE FROM posts WHERE dbId = (SELECT MAX(dbId) FROM posts)")
    void deleteLast();

    @Query("SELECT COUNT(*) FROM posts")
    int getCount();

    @Query("DELETE FROM posts")
    void deleteAll();
}
```

═══════════════════════════════════════
FAJL 7 – AppDatabase.java
New → Java Class → AppDatabase
═══════════════════════════════════════

```java
package com.example.kolokvijum2; // ← MENJAJ

import androidx.room.Database;
import androidx.room.Room;
import androidx.room.RoomDatabase;
import android.content.Context;

@Database(entities = {Post.class}, version = 1) // ← MENJAJ: Post.class → tvoja klasa
public abstract class AppDatabase extends RoomDatabase {

    public abstract PostDao postDao(); // ← MENJAJ: PostDao → tvoj Dao

    private static AppDatabase instance;

    public static synchronized AppDatabase getInstance(Context context) {
        if (instance == null) {
            instance = Room.databaseBuilder(
                    context.getApplicationContext(),
                    AppDatabase.class,
                    "baza.db" // ← MENJAJ: naziv baze
            ).allowMainThreadQueries().build();
        }
        return instance;
    }
}
```

═══════════════════════════════════════
FAJL 8 – PostResponse.java (← MENJAJ naziv)
New → Java Class → PostResponse
═══════════════════════════════════════

```java
package com.example.kolokvijum2; // ← MENJAJ

public class PostResponse { // ← MENJAJ naziv

    // ← MENJAJ: polja prema JSON-u sa servera
    public int id;
    public String title;
    public String body;
    public int userId;
}
```

═══════════════════════════════════════
FAJL 9 – ApiService.java
New → Java Class → Interface → ApiService
═══════════════════════════════════════

```java
package com.example.kolokvijum2; // ← MENJAJ

import java.util.List;
import retrofit2.Call;
import retrofit2.http.Body;
import retrofit2.http.DELETE;
import retrofit2.http.GET;
import retrofit2.http.POST;
import retrofit2.http.PUT;
import retrofit2.http.Path;
import retrofit2.http.Query;

public interface ApiService {

    // ← MENJAJ: putanju i tip podatka
    @GET("/mock-server/dummy-json/posts")
    Call<List<PostResponse>> getPosts();

    // Otkomentiši ako zadatak traži GET po ID-u
    // @GET("/posts/{id}")
    // Call<PostResponse> getPostById(@Path("id") int id);

    // Otkomentiši ako zadatak traži filtriranje
    // @GET("/posts")
    // Call<List<PostResponse>> getPostsByUser(@Query("userId") int id);

    // Otkomentiši ako zadatak traži POST
    // @POST("/posts")
    // Call<PostResponse> createPost(@Body PostResponse post);

    // Otkomentiši ako zadatak traži PUT
    // @PUT("/posts/{id}")
    // Call<PostResponse> updatePost(@Path("id") int id, @Body PostResponse post);

    // Otkomentiši ako zadatak traži DELETE sa servera
    // @DELETE("/posts/{id}")
    // Call<Void> deletePost(@Path("id") int id);
}
```

═══════════════════════════════════════
FAJL 10 – RetrofitClient.java
New → Java Class → RetrofitClient
═══════════════════════════════════════

```java
package com.example.kolokvijum2; // ← MENJAJ

import retrofit2.Retrofit;
import retrofit2.converter.gson.GsonConverterFactory;

public class RetrofitClient {

    private static final String BASE_URL = "https://app.beeceptor.com"; // ← MENJAJ: URL bez "/" na kraju

    private static Retrofit retrofit;

    public static ApiService getService() {
        if (retrofit == null) {
            retrofit = new Retrofit.Builder()
                    .baseUrl(BASE_URL)
                    .addConverterFactory(GsonConverterFactory.create())
                    .build();
        }
        return retrofit.create(ApiService.class);
    }
}
```

═══════════════════════════════════════
FAJL 11 – MyApp.java
New → Java Class → MyApp
═══════════════════════════════════════

```java
package com.example.kolokvijum2; // ← MENJAJ

import android.app.Application;
import android.app.NotificationChannel;
import android.app.NotificationManager;
import android.os.Build;

public class MyApp extends Application {

    public static final String CHANNEL_ID = "moj_kanal"; // ← MENJAJ ako hoćeš

    @Override
    public void onCreate() {
        super.onCreate();
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            NotificationChannel channel = new NotificationChannel(
                    CHANNEL_ID,
                    "Kanal", // ← MENJAJ: naziv kanala
                    NotificationManager.IMPORTANCE_DEFAULT
            );
            getSystemService(NotificationManager.class).createNotificationChannel(channel);
        }
    }
}
```

═══════════════════════════════════════
FAJL 12 – MainActivity.java
═══════════════════════════════════════

```java
package com.example.kolokvijum2; // ← MENJAJ

import android.Manifest;
import android.content.Context;
import android.content.SharedPreferences;
import android.content.pm.PackageManager;
import android.database.Cursor;
import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.location.Location;
import android.location.LocationListener;
import android.location.LocationManager;
import android.net.Uri;
import android.os.Bundle;
import android.os.Environment;
import android.provider.ContactsContract;
import android.widget.*;
import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.app.NotificationCompat;
import androidx.core.app.NotificationManagerCompat;
import androidx.core.content.FileProvider;
import java.io.File;
import java.io.IOException;
import java.text.SimpleDateFormat;
import java.util.*;
import retrofit2.Call;
import retrofit2.Callback;
import retrofit2.Response;

public class MainActivity extends AppCompatActivity implements SensorEventListener {

    // ── UI ──────────────────────────────────────────────────────
    // ← MENJAJ: id-eve da odgovaraju activity_main.xml
    TextView    tvLokacija;
    ImageButton ibKamera;
    ImageView   ivFoto;
    Switch      switchPosts;
    Button      btnAkcija;

    // ── SENZORI ─────────────────────────────────────────────────
    // Ostavi samo one koje zadatak pominje, ostale obriši
    SensorManager sensorManager;
    Sensor akcelerometar;   // TYPE_ACCELEROMETER
    Sensor ziroskop;        // TYPE_GYROSCOPE
    Sensor linearAcc;       // TYPE_LINEAR_ACCELERATION
    Sensor magnetno;        // TYPE_MAGNETIC_FIELD
    Sensor proximity;       // TYPE_PROXIMITY

    // Vrednosti senzora
    float axX, axY, axZ;   // akcelerometar
    float gyX, gyY, gyZ;   // žiroskop
    float laX, laY, laZ;   // linearni
    float mgX, mgY, mgZ;   // magnetno
    float prX;              // proximity

    // ── SHAKE ────────────────────────────────────────────────────
    // Obriši ako zadatak ne pominje shake
    private float   lastX, lastY, lastZ;
    private boolean shakeInit     = false;
    private long    lastShakeTime = 0;
    private static final float SHAKE_THRESHOLD = 2.0f; // ← MENJAJ: osetljivost

    // ── LOKACIJA ─────────────────────────────────────────────────
    LocationManager locationManager;

    // ── KAMERA ───────────────────────────────────────────────────
    Uri    fotoUri;
    String fotoPath;
    ActivityResultLauncher<Uri> cameraLauncher;

    // ── BAZA ─────────────────────────────────────────────────────
    AppDatabase db;
    PostDao     postDao; // ← MENJAJ: PostDao → tvoj Dao

    // ── SHARED PREFERENCES ───────────────────────────────────────
    private static final String PREFS_NAME = "moje_prefs"; // ← MENJAJ ako hoćeš

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // ── 1. POVEZI UI ─────────────────────────────────────────
        // ← MENJAJ: R.id.naziv → tvoji id-evi iz XML
        tvLokacija  = findViewById(R.id.tvLokacija);
        ibKamera    = findViewById(R.id.ibKamera);
        ivFoto      = findViewById(R.id.ivFoto);
        switchPosts = findViewById(R.id.switchPosts);
        btnAkcija   = findViewById(R.id.btnAkcija);

        // ── 2. BAZA ──────────────────────────────────────────────
        db      = AppDatabase.getInstance(this);
        postDao = db.postDao(); // ← MENJAJ: postDao() → tvoj dao

        // ── 3. SENZORI ───────────────────────────────────────────
        // Obriši senzore koje ne koristiš
        sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);
        akcelerometar = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
        ziroskop      = sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);
        linearAcc     = sensorManager.getDefaultSensor(Sensor.TYPE_LINEAR_ACCELERATION);
        magnetno      = sensorManager.getDefaultSensor(Sensor.TYPE_MAGNETIC_FIELD);
        proximity     = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);

        // ── 4. PERMISIJE ─────────────────────────────────────────
        // Ostavi samo one koje zadatak traži
        ActivityCompat.requestPermissions(this, new String[]{
                Manifest.permission.CAMERA,
                Manifest.permission.ACCESS_FINE_LOCATION,
                Manifest.permission.READ_CONTACTS
        }, 100);

        // ── 5. KAMERA LAUNCHER ───────────────────────────────────
        cameraLauncher = registerForActivityResult(
            new ActivityResultContracts.TakePicture(),
            success -> {
                if (success) {
                    ivFoto.setImageURI(null);
                    ivFoto.setImageURI(fotoUri);
                    // ← MENJAJ: koji senzor prikazuješ u Toast-u
                    // žiroskop → gyX, gyY, gyZ
                    // akcelerometar → axX, axY, axZ
                    // linearni → laX, laY, laZ
                    Toast.makeText(this,
                        "X:" + gyX + " Y:" + gyY + " Z:" + gyZ,
                        Toast.LENGTH_SHORT).show();
                }
            });

        // ── 6. KLIK KAMERA ───────────────────────────────────────
        ibKamera.setOnClickListener(v -> {
            try {
                File f = napraviFotoFajl();
                fotoUri = FileProvider.getUriForFile(this,
                        "com.example.kolokvijum2.fileprovider", // ← MENJAJ: tvoj paket
                        f);
                cameraLauncher.launch(fotoUri);
            } catch (IOException e) { e.printStackTrace(); }
        });

        // ── 7. SWITCH ────────────────────────────────────────────
        switchPosts.setOnCheckedChangeListener((btn, isOn) -> {
            if (isOn) {
                if (postDao.getCount() == 0) {
                    ucitajIzMreze();
                } else {
                    // ← MENJAJ: getFirst() ili getLast()
                    // ← MENJAJ: .title → tvoje polje
                    Post objekat = postDao.getFirst();
                    if (objekat != null)
                        Toast.makeText(this,
                            "Vrednost: " + objekat.title,
                            Toast.LENGTH_LONG).show();
                }
            } else {
                // ← MENJAJ: "tekst" → ključ iz zadatka
                getSharedPreferences(PREFS_NAME, MODE_PRIVATE)
                    .edit()
                    .putString("tekst", tvLokacija.getText().toString())
                    .apply();
                // ← MENJAJ: "ASC" → prvi kontakt, "DESC" → poslednji
                tvLokacija.setText(uzmiKontakt("ASC"));
            }
        });

        // ── 8. BUTTON ────────────────────────────────────────────
        btnAkcija.setOnClickListener(v -> {
            if (postDao.getCount() == 0) {
                posaljiNotifikaciju("Nema više postova!"); // ← MENJAJ: tekst
            } else {
                postDao.deleteFirst(); // ← MENJAJ: deleteFirst() ili deleteLast()
                if (postDao.getCount() == 0)
                    posaljiNotifikaciju("Nema više postova!"); // ← MENJAJ: tekst
                else
                    Toast.makeText(this, "Obrisano!", Toast.LENGTH_SHORT).show();
            }
        });
    }

    // ── LOKACIJA ─────────────────────────────────────────────────
    void startujLokaciju() {
        locationManager = (LocationManager) getSystemService(Context.LOCATION_SERVICE);
        if (ActivityCompat.checkSelfPermission(this,
                Manifest.permission.ACCESS_FINE_LOCATION)
                != PackageManager.PERMISSION_GRANTED) return;
        locationManager.requestLocationUpdates(
                LocationManager.GPS_PROVIDER, // ← MENJAJ: GPS_PROVIDER ili NETWORK_PROVIDER
                5000, 0,
                new LocationListener() {
                    @Override
                    public void onLocationChanged(Location loc) {
                        tvLokacija.setText(
                            "Lat: " + loc.getLatitude() +
                            "\nLng: " + loc.getLongitude());
                    }
                });
    }

    // ── KAMERA FAJL ──────────────────────────────────────────────
    File napraviFotoFajl() throws IOException {
        String stamp = new SimpleDateFormat("yyyyMMdd_HHmmss",
                Locale.getDefault()).format(new Date());
        File dir  = getExternalFilesDir(Environment.DIRECTORY_PICTURES);
        File fajl = File.createTempFile("FOTO_" + stamp, ".jpg", dir);
        fotoPath  = fajl.getAbsolutePath();
        return fajl;
    }

    // ── RETROFIT ─────────────────────────────────────────────────
    void ucitajIzMreze() {
        RetrofitClient.getService().getPosts().enqueue( // ← MENJAJ: getPosts() → tvoja metoda
            new Callback<List<PostResponse>>() { // ← MENJAJ: PostResponse → tvoj response
                @Override
                public void onResponse(Call<List<PostResponse>> call,
                                       Response<List<PostResponse>> response) {
                    if (response.isSuccessful() && response.body() != null) {
                        List<PostResponse> svi = response.body();
                        List<Post> lista = new ArrayList<>();
                        int limit = Math.min(10, svi.size()); // ← MENJAJ: broj
                        for (int i = 0; i < limit; i++) {
                            PostResponse pr = svi.get(i);
                            Post p = new Post(); // ← MENJAJ: Post → tvoja klasa
                            // ← MENJAJ: mapiranje polja
                            p.id     = pr.id;
                            p.title  = pr.title;
                            p.body   = pr.body;
                            p.userId = pr.userId;
                            lista.add(p);
                        }
                        postDao.insertAll(lista); // ← MENJAJ: postDao → tvoj dao
                        Toast.makeText(MainActivity.this,
                            "Upisano!", Toast.LENGTH_SHORT).show();
                    }
                }
                @Override
                public void onFailure(Call<List<PostResponse>> call, Throwable t) {
                    Toast.makeText(MainActivity.this,
                        "Greška: " + t.getMessage(), Toast.LENGTH_SHORT).show();
                }
            });
    }

    // ── NOTIFIKACIJA ─────────────────────────────────────────────
    void posaljiNotifikaciju(String tekst) {
        NotificationCompat.Builder b =
            new NotificationCompat.Builder(this, MyApp.CHANNEL_ID)
                .setSmallIcon(android.R.drawable.ic_dialog_info)
                .setContentTitle("Obaveštenje") // ← MENJAJ ako hoćeš
                .setContentText(tekst)
                .setPriority(NotificationCompat.PRIORITY_DEFAULT);
        NotificationManagerCompat.from(this).notify(1, b.build());
    }

    // ── KONTAKTI ─────────────────────────────────────────────────
    // "ASC"  → prvi kontakt po abecedi
    // "DESC" → poslednji kontakt po abecedi
    String uzmiKontakt(String sortiranje) {
        if (ActivityCompat.checkSelfPermission(this,
                Manifest.permission.READ_CONTACTS)
                != PackageManager.PERMISSION_GRANTED)
            return "Nema permisije";
        Cursor c = getContentResolver().query(
            ContactsContract.Contacts.CONTENT_URI, null, null, null,
            ContactsContract.Contacts.DISPLAY_NAME + " " + sortiranje);
        if (c != null && c.moveToFirst()) {
            int idx = c.getColumnIndex(ContactsContract.Contacts.DISPLAY_NAME);
            String ime = (idx >= 0) ? c.getString(idx) : "?";
            c.close();
            return ime;
        }
        return "Nema kontakta";
    }

    // ── SHARED PREFERENCES ───────────────────────────────────────
    String citajIzPrefs(String kljuc) {
        return getSharedPreferences(PREFS_NAME, MODE_PRIVATE)
                   .getString(kljuc, "");
    }

    // ── SENZORI ŽIVOTNI CIKLUS ───────────────────────────────────
    @Override
    protected void onResume() {
        super.onResume();
        // Obriši senzore koje ne koristiš
        if (akcelerometar != null)
            sensorManager.registerListener(this, akcelerometar, SensorManager.SENSOR_DELAY_NORMAL);
        if (ziroskop != null)
            sensorManager.registerListener(this, ziroskop, SensorManager.SENSOR_DELAY_NORMAL);
        if (linearAcc != null)
            sensorManager.registerListener(this, linearAcc, SensorManager.SENSOR_DELAY_NORMAL);
        if (magnetno != null)
            sensorManager.registerListener(this, magnetno, SensorManager.SENSOR_DELAY_NORMAL);
        if (proximity != null)
            sensorManager.registerListener(this, proximity, SensorManager.SENSOR_DELAY_NORMAL);
        startujLokaciju();
    }

    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
    }

    // ── onSensorChanged ──────────────────────────────────────────
    @Override
    public void onSensorChanged(SensorEvent event) {
        float x = event.values[0];
        float y = event.values[1];
        float z = event.values.length > 2 ? event.values[2] : 0;

        if (event.sensor.getType() == Sensor.TYPE_ACCELEROMETER) {
            axX = x; axY = y; axZ = z;

            // Tekst dugmeta = akcelerometar
            // Ako zadatak kaže žiroskop → premesti setText dole u GYROSCOPE blok
            btnAkcija.setText(String.format(Locale.getDefault(),
                "X:%.1f Y:%.1f Z:%.1f", axX, axY, axZ));

            // ── SHAKE ─────────────────────────────────────────────
            // Obriši ako zadatak ne pominje shake
            long now = System.currentTimeMillis();
            if (!shakeInit) {
                lastX = x; lastY = y; lastZ = z; shakeInit = true;
            } else {
                float dX = x-lastX, dY = y-lastY, dZ = z-lastZ;
                lastX = x; lastY = y; lastZ = z;
                float speed = (float) Math.sqrt(dX*dX + dY*dY + dZ*dZ);
                if (speed > SHAKE_THRESHOLD && now - lastShakeTime > 500) {
                    lastShakeTime = now;
                    Toast.makeText(this, "Shake!", Toast.LENGTH_SHORT).show(); // ← MENJAJ tekst
                }
            }

        } else if (event.sensor.getType() == Sensor.TYPE_GYROSCOPE) {
            gyX = x; gyY = y; gyZ = z;
            // Otkomentiši ako zadatak kaže tekst dugmeta = žiroskop
            // btnAkcija.setText(String.format(Locale.getDefault(),
            //     "X:%.1f Y:%.1f Z:%.1f", gyX, gyY, gyZ));

        } else if (event.sensor.getType() == Sensor.TYPE_LINEAR_ACCELERATION) {
            laX = x; laY = y; laZ = z;

        } else if (event.sensor.getType() == Sensor.TYPE_MAGNETIC_FIELD) {
            mgX = x; mgY = y; mgZ = z;

        } else if (event.sensor.getType() == Sensor.TYPE_PROXIMITY) {
            prX = x;
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) { }
}
```

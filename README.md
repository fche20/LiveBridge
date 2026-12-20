# LiveBridge
.github/workflows/build.yml
name: Generar APK

on:
  workflow_dispatch:
  push:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - uses: android-actions/setup-android@v3

      - name: Crear proyecto Android
        run: |
          mkdir -p app/src/main/java/com/example/livebridge

          cat > settings.gradle <<'EOF'
          pluginManagement {
              repositories {
                  google()
                  mavenCentral()
                  gradlePluginPortal()
              }
          }
          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories {
                  google()
                  mavenCentral()
              }
          }
          rootProject.name = "LiveBridge"
          include(":app")
          EOF

          cat > build.gradle <<'EOF'
          plugins {
              id 'com.android.application' version '8.5.2' apply false
              id 'org.jetbrains.kotlin.android' version '1.9.24' apply false
          }
          EOF

          cat > gradle.properties <<'EOF'
          org.gradle.jvmargs=-Xmx2048m
          android.useAndroidX=true
          EOF

          cat > app/build.gradle <<'EOF'
          plugins {
              id 'com.android.application'
              id 'org.jetbrains.kotlin.android'
          }

          android {
              namespace 'com.example.livebridge'
              compileSdk 34

              defaultConfig {
                  applicationId "com.example.livebridge"
                  minSdk 26
                  targetSdk 34
                  versionCode 1
                  versionName "1.0"
              }

              compileOptions {
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }

              kotlinOptions {
                  jvmTarget = '17'
              }
          }

          dependencies {
              implementation 'com.google.mlkit:translate:17.0.3'
              implementation 'org.jetbrains.kotlin:kotlin-stdlib:1.9.24'
          }
          EOF

          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.RECORD_AUDIO" />
              <uses-permission android:name="android.permission.INTERNET" />
              <uses-feature android:name="android.hardware.microphone" android:required="true" />

              <application
                  android:allowBackup="false"
                  android:label="LiveBridge"
                  android:theme="@android:style/Theme.Material.Light">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF

          cat > app/src/main/java/com/example/livebridge/MainActivity.kt <<'EOF'
          package com.example.livebridge

          import android.Manifest
          import android.app.Activity
          import android.content.Intent
          import android.content.pm.PackageManager
          import android.os.Bundle
          import android.os.Handler
          import android.os.Looper
          import android.speech.RecognitionListener
          import android.speech.RecognizerIntent
          import android.speech.SpeechRecognizer
          import android.speech.tts.TextToSpeech
          import android.speech.tts.UtteranceProgressListener
          import android.view.View
          import android.view.WindowManager
          import android.widget.ArrayAdapter
          import android.widget.Button
          import android.widget.LinearLayout
          import android.widget.ScrollView
          import android.widget.Spinner
          import android.widget.TextView
          import com.google.mlkit.nl.translate.TranslateLanguage
          import com.google.mlkit.nl.translate.Translation
          import com.google.mlkit.nl.translate.Translator
          import com.google.mlkit.nl.translate.TranslatorOptions
          import java.util.Locale

          class MainActivity : Activity() {

              data class Lang(val name: String, val ml: String, val speech: String)

              private val languages = listOf(
                  Lang("Inglés", "en", "en-US"),
                  Lang("Portugués", "pt", "pt-BR"),
                  Lang("Francés", "fr", "fr-FR"),
                  Lang("Alemán", "de", "de-DE"),
                  Lang("Italiano", "it", "it-IT"),
                  Lang("Japonés", "ja", "ja-JP"),
                  Lang("Coreano", "ko", "ko-KR"),
                  Lang("Chino simplificado", "zh", "zh-CN"),
                  Lang("Árabe", "ar", "ar-SA"),
                  Lang("Ruso", "ru", "ru-RU"),
                  Lang("Hindi", "hi", "hi-IN"),
                  Lang("Indonesio", "id", "id-ID"),
                  Lang("Turco", "tr", "tr-TR"),
                  Lang("Neerlandés", "nl", "nl-NL"),
                  Lang("Vietnamita", "vi", "vi-VN"),
                  Lang("Tailandés", "th", "th-TH"),
                  Lang("Polaco", "pl", "pl-PL"),
                  Lang("Ucraniano", "uk", "ua-UA")
              )

              private val MODE_NONE = 0
              private val MODE_LIVE = 1
              private val MODE_ANSWER = 2

              private val handler = Handler(Looper.getMainLooper())
              private var recognizer: SpeechRecognizer? = null
              private var session = 0
              private var mode = MODE_NONE
              private var liveWanted = false
              private var speaking = false
              private var heard = languages[0]

              private var tts: TextToSpeech? = null
              private var ttsReady = false

              private val translators = mutableMapOf<String, Translator>()
              private var pendingPermission: (() -> Unit)? = null

              private lateinit var languageSpinner: Spinner
              private lateinit var statusText: TextView
              private lateinit var heardOriginalText: TextView
              private lateinit var heardSpanishText: TextView
              private lateinit var mySpanishText: TextView
              private lateinit var myAnswerText: TextView
              private lateinit var listenButton: Button
              private lateinit var respondButton: Button

              override fun onCreate(savedInstanceState: Bundle?) {
                  super.onCreate(savedInstanceState)
                  window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)

                  val root = LinearLayout(this).apply {
                      orientation = LinearLayout.VERTICAL
                      setPadding(32, 32, 32, 40)
                  }

                  val title = textView("LIVE → ESPAÑOL → LIVE", 22f, true)
                  root.addView(title)

                  root.addView(textView(
                      "Instala esta aplicación en el teléfono que NO transmite el LIVE. " +
                      "El otro móvil debe reproducir el LIVE por su altavoz.",
                      15f, false
                  ))

                  root.addView(textView("Idioma que se escucha en el LIVE:", 16f, true))

                  languageSpinner = Spinner(this).apply {
                      adapter = ArrayAdapter(
                          this@MainActivity,
                          android.R.layout.simple_spinner_item,
                          languages.map { it.name }
                      ).also {
                          it.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
                      }
                  }
                  root.addView(languageSpinner)

                  statusText = textView("Pulsa «Escuchar LIVE».", 17f, true)
                  root.addView(statusText)

                  listenButton = Button(this).apply {
                      text = "Escuchar LIVE"
                      setOnClickListener {
                          if (liveWanted) stopLive() else startLive()
                      }
                  }
                  root.addView(listenButton)

                  heardOriginalText = textView("Original: —", 16f, false)
                  root.addView(heardOriginalText)

                  heardSpanishText = textView("Traducción al español: —", 20f, true)
                  root.addView(heardSpanishText)

                  respondButton = Button(this).apply {
                      text = "RESPONDER EN EL IDIOMA DEL LIVE"
                      setOnClickListener { startAnswer() }
                  }
                  root.addView(respondButton)

                  mySpanishText = textView("Tu respuesta en español: —", 16f, false)
                  root.addView(mySpanishText)

                  myAnswerText = textView("Lo que sonará hacia el LIVE: —", 20f, true)
                  root.addView(myAnswerText)

                  root.addView(textView(
                      "Acerca el altavoz del móvil del LIVE al micrófono de este teléfono. " +
                      "La voz de tu respuesta saldrá por el altavoz de este teléfono; " +
                      "el micrófono del móvil que transmite el LIVE debe captarla.",
                      14f, false
                  ))

                  val scroll = ScrollView(this)
                  scroll.addView(root)
                  setContentView(scroll)

                  tts = TextToSpeech(this) { result ->
                      ttsReady = result == TextToSpeech.SUCCESS
                      tts?.setOnUtteranceProgressListener(object : UtteranceProgressListener() {
                          override fun onStart(id: String?) {}

                          override fun onDone(id: String?) {
                              runOnUiThread {
                                  speaking = false
                                  respondButton.isEnabled = true
                                  statusText.text = "Respuesta enviada por altavoz."
                                  scheduleLiveListening(1000)
                              }
                          }

                          @Deprecated("Deprecated in Java")
                          override fun onError(id: String?) {
                              runOnUiThread {
                                  speaking = false
                                  respondButton.isEnabled = true
                                  statusText.text = "Error de voz. Revisa el idioma instalado en Síntesis de voz."
                                  scheduleLiveListening(1000)
                              }
                          }
                      })
                  }
              }

              private fun textView(value: String, size: Float, bold: Boolean): TextView {
                  return TextView(this).apply {
                      text = value
                      textSize = size
                      setPadding(4, 14, 4, 10)
                      if (bold) setTypeface(typeface, android.graphics.Typeface.BOLD)
                  }
              }

              private fun currentLanguage(): Lang {
                  return languages[languageSpinner.selectedItemPosition.coerceAtLeast(0)]
              }

              private fun withMicrophone(action: () -> Unit) {
                  if (checkSelfPermission(Manifest.permission.RECORD_AUDIO) ==
                      PackageManager.PERMISSION_GRANTED
                  ) {
                      action()
                  } else {
                      pendingPermission = action
                      requestPermissions(arrayOf(Manifest.permission.RECORD_AUDIO), 100)
                  }
              }

              override fun onRequestPermissionsResult(
                  requestCode: Int,
                  permissions: Array<out String>,
                  grantResults: IntArray
              ) {
                  super.onRequestPermissionsResult(requestCode, permissions, grantResults)
                  if (requestCode == 100) {
                      val action = pendingPermission
                      pendingPermission = null
                      if (grantResults.isNotEmpty() &&
                          grantResults[0] == PackageManager.PERMISSION_GRANTED
                      ) {
                          action?.invoke()
                      } else {
                          statusText.text = "Necesito permiso de micrófono."
                      }
                  }
              }

              private fun startLive() {
                  if (!SpeechRecognizer.isRecognitionAvailable(this)) {
                      statusText.text = "Este teléfono no tiene servicio de reconocimiento de voz."
                      return
                  }
                  withMicrophone {
                      if (speaking || mode == MODE_ANSWER) {
                          statusText.text = "Espera a que termine la respuesta."
                          return@withMicrophone
                      }
                      liveWanted = true
                      listenButton.text = "Detener escucha"
                      startRecognition(currentLanguage().speech, MODE_LIVE)
                  }
              }

              private fun stopLive() {
                  liveWanted = false
                  handler.removeCallbacksAndMessages(null)
                  listenButton.text = "Escuchar LIVE"
                  if (mode == MODE_LIVE) {
                      mode = MODE_NONE
                      stopRecognizer()
                  }
                  statusText.text = "Escucha detenida."
              }

              private fun startAnswer() {
                  withMicrophone {
                      if (speaking) {
                          statusText.text = "Espera a que termine la voz anterior."
                          return@withMicrophone
                      }

                      if (!liveWanted) heard = currentLanguage()

                      mode = MODE_NONE
                      stopRecognizer()
                      respondButton.isEnabled = false
                      statusText.text = "Habla tu respuesta en español…"

                      handler.postDelayed({
                          if (!speaking) {
                              startRecognition("es-ES", MODE_ANSWER)
                          }
                      }, 300)
                  }
              }

              private fun stopRecognizer() {
                  session++
                  recognizer?.cancel()
                  recognizer?.destroy()
                  recognizer = null
              }

              private fun startRecognition(language: String, newMode: Int) {
                  stopRecognizer()
                  mode = newMode
                  if (newMode == MODE_LIVE) heard = currentLanguage()
                  val mySession = session

                  val r = SpeechRecognizer.createSpeechRecognizer(this)
                  recognizer = r

                  r.setRecognitionListener(object : RecognitionListener {
                      override fun onReadyForSpeech(params: Bundle?) {
                          if (mySession != session) return
                          statusText.text = if (newMode == MODE_LIVE)
                              "Escuchando el altavoz del otro móvil…"
                          else
                              "Habla ahora en español…"
                      }

                      override fun onResults(results: Bundle?) {
                          if (mySession != session) return
                          val spoken = results
                              ?.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)
                              ?.firstOrNull().orEmpty()

                          mode = MODE_NONE

                          if (spoken.isBlank()) {
                              respondButton.isEnabled = true
                              statusText.text = "No se entendió el audio."
                              scheduleLiveListening(800)
                              return
                          }

                          if (newMode == MODE_LIVE) {
                              heardOriginalText.text = "Original: $spoken"
                              statusText.text = "Traduciendo…"

                              translate(spoken, heard.ml, TranslateLanguage.SPANISH) { translated ->
                                  runOnUiThread {
                                      if (translated != null) {
                                          heardSpanishText.text =
                                              "Traducción al español: $translated"
                                      } else {
                                          heardSpanishText.text =
                                              "No se pudo traducir. Comprueba Internet."
                                      }
                                  }
                              }
                              scheduleLiveListening(250)
                          } else {
                              respondButton.isEnabled = false
                              mySpanishText.text = "Tu respuesta en español: $spoken"
                              statusText.text = "Traduciendo tu respuesta…"
                              val target = heard

                              translate(spoken, TranslateLanguage.SPANISH, target.ml) { translated ->
                                  runOnUiThread {
                                      if (translated == null) {
                                          respondButton.isEnabled = true
                                          statusText.text =
                                              "No se pudo traducir. Comprueba Internet."
                                          scheduleLiveListening(1200)
                                      } else {
                                          myAnswerText.text =
                                              "Lo que sonará hacia el LIVE: $translated"
                                          speakAnswer(translated, target)
                                      }
                                  }
                              }
                          }
                      }

                      override fun onError(error: Int) {
                          if (mySession != session || mode == MODE_NONE) return
                          mode = MODE_NONE

                          if (error == SpeechRecognizer.ERROR_INSUFFICIENT_PERMISSIONS) {
                              liveWanted = false
                              listenButton.text = "Escuchar LIVE"
                              statusText.text = "Permiso de micrófono rechazado."
                          } else if (newMode == MODE_ANSWER) {
                              statusText.text =
                                  "No se entendió tu respuesta. Pulsa Responder de nuevo."
                              respondButton.isEnabled = true
                          } else {
                              statusText.text = "Reanudando escucha…"
                          }
                          scheduleLiveListening(1000)
                      }

                      override fun onBeginningOfSpeech() {}
                      override fun onRmsChanged(rmsdB: Float) {}
                      override fun onBufferReceived(buffer: ByteArray?) {}
                      override fun onEndOfSpeech() {}
                      override fun onPartialResults(partialResults: Bundle?) {}
                      override fun onEvent(eventType: Int, params: Bundle?) {}
                  })

                  val intent = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH).apply {
                      putExtra(
                          RecognizerIntent.EXTRA_LANGUAGE_MODEL,
                          RecognizerIntent.LANGUAGE_MODEL_FREE_FORM
                      )
                      putExtra(RecognizerIntent.EXTRA_LANGUAGE, language)
                      putExtra(RecognizerIntent.EXTRA_LANGUAGE_PREFERENCE, language)
                      putExtra(RecognizerIntent.EXTRA_MAX_RESULTS, 1)
                      putExtra(RecognizerIntent.EXTRA_PARTIAL_RESULTS, false)
                      putExtra(
                          RecognizerIntent.EXTRA_SPEECH_INPUT_COMPLETE_SILENCE_LENGTH_MILLIS,
                          900L
                      )
                  }

                  try {
                      r.startListening(intent)
                  } catch (e: Exception) {
                      mode = MODE_NONE
                      respondButton.isEnabled = true
                      statusText.text = "No se pudo abrir el micrófono."
                      scheduleLiveListening(1500)
                  }
              }

              private fun scheduleLiveListening(delay: Long) {
                  handler.postDelayed({
                      if (liveWanted && mode == MODE_NONE && !speaking) {
                          startRecognition(currentLanguage().speech, MODE_LIVE)
                      }
                  }, delay)
              }

              private fun translate(
                  text: String,
                  source: String,
                  target: String,
                  finished: (String?) -> Unit
              ) {
                  val key = "$source-$target"
                  val translator = translators[key] ?: Translation.getClient(
                      TranslatorOptions.Builder()
                          .setSourceLanguage(source)
                          .setTargetLanguage(target)
                          .build()
                  ).also { translators[key] = it }

                  translator.downloadModelIfNeeded()
                      .addOnSuccessListener {
                          translator.translate(text)
                              .addOnSuccessListener { finished(it) }
                              .addOnFailureListener { finished(null) }
                      }
                      .addOnFailureListener { finished(null) }
              }

              private fun speakAnswer(text: String, target: Lang) {
                  if (!ttsReady || tts == null) {
                      respondButton.isEnabled = true
                      statusText.text = "La voz del teléfono todavía no está disponible."
                      scheduleLiveListening(1000)
                      return
                  }

                  val result = tts!!.setLanguage(Locale.forLanguageTag(target.speech))
                  if (result == TextToSpeech.LANG_MISSING_DATA ||
                      result == TextToSpeech.LANG_NOT_SUPPORTED
                  ) {
                      respondButton.isEnabled = true
                      statusText.text =
                          "Falta instalar la voz de ${target.name} en Síntesis de voz."
                      scheduleLiveListening(1000)
                      return
                  }

                  speaking = true
                  statusText.text =
                      "Sonando hacia el micrófono del móvil que hace el LIVE…"

                  val parameters = Bundle().apply {
                      putFloat(TextToSpeech.Engine.KEY_PARAM_VOLUME, 1.0f)
                  }

                  tts!!.speechRate = 0.95f
                  tts!!.speak(text, TextToSpeech.QUEUE_FLUSH, parameters, "live-answer")
              }

              override fun onDestroy() {
                  liveWanted = false
                  handler.removeCallbacksAndMessages(null)
                  stopRecognizer()
                  tts?.stop()
                  tts?.shutdown()
                  translators.values.forEach { it.close() }
                  super.onDestroy()
              }
          }
          EOF

      - name: Descargar Gradle
        run: |
          curl -fsSL https://services.gradle.org/distributions/gradle-8.7-bin.zip -o /tmp/gradle.zip
          unzip -q /tmp/gradle.zip -d /tmp

      - name: Compilar APK
        run: /tmp/gradle-8.7/bin/gradle assembleDebug --no-daemon --stacktrace

      - name: Subir APK para descargar
        uses: actions/upload-artifact@v4
        with:
          name: LiveBridge-apk
          path: app/build/outputs/apk/debug/app-debug.apk

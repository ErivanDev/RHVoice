# 🎤 RHVoice TTS in Unity (Android / Oculus Quest)

## 🧩 Overview

This guide shows how to:

* Build RHVoice for Android (`.so`)
* Integrate it into Unity
* Configure voice data (language + voice)
* Play TTS audio in real time (low latency)

---

# ⚙️ 1. Clone RHVoice

```bash
git clone https://github.com/ErivanDev/RHVoice.git
cd RHVoice
```

---

# 🔨 2. Build for Android

## ✅ Requirements

* Android NDK (recommended: r25)
* CMake
* Linux or WSL

---

## 📦 2.1 Build arm64-v8a (REQUIRED for Quest)

```bash
mkdir build-arm64-v8a
cd build-arm64-v8a

export NDK=~/Android/Sdk/ndk/25.1.8937393

cmake .. \
 -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake \
 -DANDROID_ABI=arm64-v8a \
 -DANDROID_PLATFORM=android-21 \
 -DCMAKE_BUILD_TYPE=Release \
 -DCMAKE_VERBOSE_MAKEFILE=ON

make -j4
```

---

## 📦 2.2 Build armeabi-v7a (OPTIONAL)

```bash
cd ~/RHVoice
mkdir build-armeabi-v7a
cd build-armeabi-v7a

export NDK=~/Android/Sdk/ndk/25.1.8937393

cmake .. \
 -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake \
 -DANDROID_ABI=armeabi-v7a \
 -DANDROID_PLATFORM=android-21 \
 -DCMAKE_BUILD_TYPE=Release

make -j4
```

---

## 📂 Verify Output

```bash
find . -name "*.so"
```

Expected:

* libRHVoice.so
* libRHVoice_core.so
* libRHVoice_audio.so

---

# 📁 3. Unity Folder Structure

```
Assets/
 └── Plugins/
     └── RHVoiceTTS/
         ├── Android/
         │   ├── arm64-v8a/
         │   │   ├── libRHVoice_core.so
         │   │   ├── libRHVoice.so
         │   │   └── libRHVoice_audio.so
         │   │
         │   └── armeabi-v7a/
         │       ├── libRHVoice_core.so
         │       ├── libRHVoice.so
         │       └── libRHVoice_audio.so
         │
         ├── Windows/
         │   └── x86_64/
         │       └── RHVoice.dll
         │
         └── Linux/
             └── x86_64/
                 ├── libRHVoice_core.so
                 └── libRHVoice.so
```

---

## ⚠️ Unity Player Settings

* Scripting Backend: **IL2CPP**
* Target Architecture: **ARM64**
* Strip Engine Code: **OFF (recommended)**

---

# 🖥️ 4. Editor Support (Windows/Linux)

## 🪟 Windows

```bash
python -m venv venv
venv\Scripts\activate

pip install wheel
pip install rhvoice-wrapper-bin --only-binary rhvoice-wrapper-bin
```

Copy:

```
venv/Lib/site-packages/rhvoice_wrapper_bin/lib/RHVoice.dll
```

To:

```
Assets/Plugins/RHVoiceTTS/Windows/x86_64/
```

---

## 🐧 Linux

```bash
python -m venv venv
source venv/bin/activate

sudo apt-get install --no-install-recommends \
 build-essential python3-pip python3-setuptools \
 python3-wheel libspeechd-dev

pip install scons lxml
pip install rhvoice-wrapper-bin
```

Copy:

```
venv/lib/python3.x/site-packages/rhvoice_wrapper_bin/lib/*.so
```

To:

```
Assets/Plugins/RHVoiceTTS/Linux/x86_64/
```

---

# 📦 5. Voice Data (CRITICAL)

## ✅ Install via Python (Recommended)

```bash
python -m venv venv
source venv/bin/activate  # or Windows activate

pip install rhvoice-wrapper-bin
```

Voice data location:

```
venv/.../site-packages/rhvoice_wrapper_data/data
```

---

## 📁 Prepare Unity Data

```
Assets/StreamingAssets/rhvoice-data/data/
```

Copy:

```
data/
 ├── languages/
 └── voices/
```

---

## 📦 Compress

```bash
cd rhvoice-data
zip -r rhvoice-data.zip data/
```

Final:

```
Assets/StreamingAssets/rhvoice-data.zip
```

---

# ⚠️ Common Mistakes

❌ Missing `languages/` folder

❌ Wrong voice name

❌ Incorrect zip structure

✔️ Must contain BOTH:

```
data/languages/
data/voices/
```

---

# 🎮 6. Unity Script Setup

Use a script similar to the one below and attach it to a GameObject in your scene.

```csharp
using UnityEngine;
using System;
using System.IO;
using System.Runtime.InteropServices;
using System.Collections;
using UnityEngine.Networking;
using System.IO.Compression;
using AOT;

[RequireComponent(typeof(AudioSource))]
public class RHVoiceTTS : MonoBehaviour
{
    public static RHVoiceTTS Instance;

    private AudioSource audioSource;
    private int sampleRate = 0;
    private int unitySampleRate = 0;
    private IntPtr engine = IntPtr.Zero;

    private float tClick;
    private float tFirstAudio;
    private float tPlayback;

    private volatile bool firstAudioFlag = false;
    private bool firstAudioHandled = false;

    private bool playbackStarted = false;
    private volatile bool playbackEvent = false;

    private float[] audioQueue = new float[48000 * 5];
    private int writePos = 0;
    private int readPos = 0;
    private int bufferedSamples = 0;
    private object audioLock = new object();

    private const int MIN_BUFFER_SAMPLES = 1024;

    private SetSampleRateCallback setSampleRateDelegate;
    private PlaySpeechCallback playSpeechDelegate;

#if UNITY_ANDROID && !UNITY_EDITOR
    [DllImport("RHVoice")]
#else
    [DllImport("RHVoice.dll")]
#endif
    static extern IntPtr RHVoice_new_tts_engine(ref RHVoiceInitParams initParams);

#if UNITY_ANDROID && !UNITY_EDITOR
    [DllImport("RHVoice")]
#else
    [DllImport("RHVoice.dll")]
#endif
    static extern void RHVoice_delete_tts_engine(IntPtr engine);

#if UNITY_ANDROID && !UNITY_EDITOR
    [DllImport("RHVoice")]
#else
    [DllImport("RHVoice.dll")]
#endif
    static extern IntPtr RHVoice_get_voice_profiles(IntPtr engine);

#if UNITY_ANDROID && !UNITY_EDITOR
    [DllImport("RHVoice")]
#else
    [DllImport("RHVoice.dll")]
#endif
    static extern IntPtr RHVoice_new_message(
        IntPtr engine,
        byte[] text,
        UIntPtr length,
        int message_type,
        ref RHVoiceSynthParams synth_params,
        IntPtr user_data
    );

#if UNITY_ANDROID && !UNITY_EDITOR
    [DllImport("RHVoice")]
#else
    [DllImport("RHVoice.dll")]
#endif
    static extern int RHVoice_speak(IntPtr message);

    [UnmanagedFunctionPointer(CallingConvention.Cdecl)]
    public delegate int PlaySpeechCallback(IntPtr samples, uint count, IntPtr userData);

    [UnmanagedFunctionPointer(CallingConvention.Cdecl)]
    public delegate int SetSampleRateCallback(int sampleRate, IntPtr userData);

    [StructLayout(LayoutKind.Sequential)]
    public struct RHVoiceCallbacks
    {
        public SetSampleRateCallback set_sample_rate;
        public PlaySpeechCallback play_speech;
        public IntPtr process_mark;
        public IntPtr word_starts;
        public IntPtr word_ends;
        public IntPtr sentence_starts;
        public IntPtr sentence_ends;
        public IntPtr play_audio;
        public IntPtr done;
    }

    [StructLayout(LayoutKind.Sequential)]
    public struct RHVoiceInitParams
    {
        public IntPtr data_path;
        public IntPtr config_path;
        public IntPtr resource_paths;
        public RHVoiceCallbacks callbacks;
        public uint options;
    }

    [StructLayout(LayoutKind.Sequential)]
    public struct RHVoiceSynthParams
    {
        public IntPtr voice_profile;
        public double absolute_rate;
        public double absolute_pitch;
        public double absolute_volume;
        public double relative_rate;
        public double relative_pitch;
        public double relative_volume;
        public int punctuation_mode;
        public IntPtr punctuation_list;
        public int capitals_mode;
        public int flags;
    }

    private string selectedVoice = null;

    void WriteSample(float s)
    {
        audioQueue[writePos] = s;
        writePos = (writePos + 1) % audioQueue.Length;

        if (bufferedSamples < audioQueue.Length)
            bufferedSamples++;
        else
            readPos = (readPos + 1) % audioQueue.Length;
    }

    // ================= STATIC CALLBACKS =================

    [MonoPInvokeCallback(typeof(SetSampleRateCallback))]
    static int OnSampleRateStatic(int sr, IntPtr userData)
    {
        Instance.sampleRate = sr;
        return 1;
    }

    [MonoPInvokeCallback(typeof(PlaySpeechCallback))]
    static int OnAudioStatic(IntPtr samples, uint count, IntPtr userData)
    {
        return Instance.OnAudioInternal(samples, count);
    }

    // ================= INSTANCE LOGIC =================

    int OnAudioInternal(IntPtr samples, uint count)
    {
        short[] temp = new short[count];
        Marshal.Copy(samples, temp, 0, (int)count);

        lock (audioLock)
        {
            for (int i = 0; i < count; i++)
            {
                float sample = temp[i] / 32768f;

                if (sampleRate == 24000 && unitySampleRate == 48000)
                {
                    float next = (i < count - 1) ? temp[i + 1] / 32768f : sample;
                    float mid = (sample + next) * 0.5f;

                    WriteSample(sample);
                    WriteSample(mid);
                }
                else
                {
                    WriteSample(sample);
                }
            }
        }

        if (!firstAudioFlag)
            firstAudioFlag = true;

        return 1;
    }

    void OnAudioFilterRead(float[] data, int channels)
    {
        lock (audioLock)
        {
            if (!playbackStarted)
            {
                if (bufferedSamples < MIN_BUFFER_SAMPLES)
                {
                    Array.Clear(data, 0, data.Length);
                    return;
                }

                playbackStarted = true;
                playbackEvent = true;
            }

            for (int i = 0; i < data.Length; i += channels)
            {
                float sample = 0f;

                if (bufferedSamples > 0)
                {
                    sample = audioQueue[readPos];
                    readPos = (readPos + 1) % audioQueue.Length;
                    bufferedSamples--;
                }

                for (int c = 0; c < channels; c++)
                    data[i + c] = sample;
            }
        }
    }

    void Update()
    {
        if (firstAudioFlag && !firstAudioHandled)
        {
            firstAudioHandled = true;
            tFirstAudio = Time.realtimeSinceStartup;
            Debug.Log("FIRST AUDIO delay: " + (tFirstAudio - tClick) + "s");
        }

        if (playbackEvent)
        {
            playbackEvent = false;
            tPlayback = Time.realtimeSinceStartup;
            Debug.Log("PLAYBACK delay: " + (tPlayback - tClick) + "s");
        }
    }

    IEnumerator Start()
    {
        Instance = this;

        audioSource = GetComponent<AudioSource>();
        audioSource.loop = true;
        audioSource.Play();

        unitySampleRate = AudioSettings.outputSampleRate;

        yield return PrepareModel();
        StartCoroutine(Warmup());
    }

    IEnumerator Warmup()
    {
        yield return new WaitForSeconds(0.5f);
        Speak("teste");
        yield return new WaitForSeconds(1f);

        lock (audioLock)
        {
            writePos = 0;
            readPos = 0;
            bufferedSamples = 0;
        }
    }

    IEnumerator PrepareModel()
    {
        string targetDir = Path.Combine(Application.persistentDataPath, "data");
        string zipName = "rhvoice-data.zip";

        if (Directory.Exists(targetDir))
        {
            InitializeTTS(targetDir);
            yield break;
        }

        string zipStreamingPath = Path.Combine(Application.streamingAssetsPath, zipName);
        string tempZipPath = Path.Combine(Application.persistentDataPath, zipName);

        if (zipStreamingPath.Contains("://"))
        {
            using (UnityWebRequest www = UnityWebRequest.Get(zipStreamingPath))
            {
                yield return www.SendWebRequest();
                if (www.result != UnityWebRequest.Result.Success)
                    yield break;

                File.WriteAllBytes(tempZipPath, www.downloadHandler.data);
            }
        }
        else
        {
            File.Copy(zipStreamingPath, tempZipPath, true);
        }

        ZipFile.ExtractToDirectory(tempZipPath, Application.persistentDataPath);
        File.Delete(tempZipPath);

        InitializeTTS(targetDir);
    }

    void InitializeTTS(string dataFolder)
    {
        setSampleRateDelegate = OnSampleRateStatic;
        playSpeechDelegate = OnAudioStatic;

        RHVoiceCallbacks callbacks = new RHVoiceCallbacks
        {
            set_sample_rate = setSampleRateDelegate,
            play_speech = playSpeechDelegate
        };

        RHVoiceInitParams init = new RHVoiceInitParams
        {
            data_path = Marshal.StringToHGlobalAnsi(dataFolder),
            config_path = Marshal.StringToHGlobalAnsi(dataFolder),
            callbacks = callbacks,
            options = 1
        };

        engine = RHVoice_new_tts_engine(ref init);

        if (engine == IntPtr.Zero)
        {
            Debug.LogError("Falha ao inicializar RHVoice");
            return;
        }

        SelectVoice();
    }

    void SelectVoice()
    {
        IntPtr voicesPtr = RHVoice_get_voice_profiles(engine);
        IntPtr currentPtr = voicesPtr;

        while (true)
        {
            IntPtr voicePtr = Marshal.ReadIntPtr(currentPtr);
            if (voicePtr == IntPtr.Zero) break;

            string voiceName = Marshal.PtrToStringAnsi(voicePtr);

            if (voiceName.Contains("Letícia"))
            {
                selectedVoice = voiceName;
                break;
            }

            currentPtr += IntPtr.Size;
        }

        if (selectedVoice == null)
            selectedVoice = "Letícia-F123";

        Debug.Log("Voice selecionada: " + selectedVoice);
    }

    public void Speak(string text)
    {
        if (engine == IntPtr.Zero)
            return;

        lock (audioLock)
        {
            writePos = 0;
            readPos = 0;
            bufferedSamples = 0;
        }

        tClick = Time.realtimeSinceStartup;
        firstAudioFlag = false;
        firstAudioHandled = false;
        playbackStarted = false;
        playbackEvent = false;

        text = "..." + text;

        byte[] textBytes = System.Text.Encoding.UTF8.GetBytes(text);
        IntPtr voicePtr = Marshal.StringToHGlobalAnsi(selectedVoice);

        RHVoiceSynthParams synth = new RHVoiceSynthParams
        {
            voice_profile = voicePtr,
            relative_rate = 1.0
        };

        IntPtr msg = RHVoice_new_message(
            engine,
            textBytes,
            (UIntPtr)textBytes.Length,
            0,
            ref synth,
            IntPtr.Zero
        );

        RHVoice_speak(msg);

        Marshal.FreeHGlobal(voicePtr);
    }

    void OnDestroy()
    {
        if (engine != IntPtr.Zero)
            RHVoice_delete_tts_engine(engine);
    }
}
```

---

# 📢 7. Usage

```csharp
if (RHVoiceTTS.Instance == null)
{
    Debug.LogError("RHVoiceTTS.Instance é NULL");
    return;
}

RHVoiceTTS.Instance.Speak("Hello World");
```

---

# 🚀 Performance Notes

* Fully offline ✅
* Works on Quest ✅
* No internet required ✅

---

# 🧠 Summary

1. Build Android `.so`
2. Add Unity plugins
3. Add voice data zip
4. Initialize engine
5. Stream audio
6. Play via Unity audio system

---

# ✅ Result

✔️ Offline TTS

✔️ Real-time playback

✔️ Oculus Quest compatible

✔️ Low latency

---

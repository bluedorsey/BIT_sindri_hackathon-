<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7f0000,50:dc2626,100:fca5a5&height=230&section=header&text=Rakshak%20%C2%B7%20MadadSetu&fontSize=56&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=Hackatron%203.0%20%C2%B7%20BIT%20Sindri%20%C2%B7%20Disaster%20Management&descSize=20&descAlignY=62" alt="Rakshak MadadSetu banner" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=21&duration=2800&pause=800&color=DC2626&center=true&vCenter=true&width=760&lines=When+every+second+counts%2C+coordination+saves+lives;One-tap+SOS+%C2%B7+shelters+%C2%B7+volunteers;Built+in+a+hackathon%2C+built+to+matter" alt="Typing animation"/>

<br/><br/>

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)
![Hackathon](https://img.shields.io/badge/Hackatron_3.0-BIT_Sindri-dc2626?style=for-the-badge)

**Our hackathon entry for disaster response: an Android app that connects people in danger with the volunteers and resources that can help.**

</div>

---

## 🆘 The idea

Disaster response is fragmented: agencies duplicate effort, people in need can't reach help, and communication fails exactly when it matters. **Rakshak** (रक्षक, "The Protector") is a coordination platform for affected people, volunteers and coordinators, designed to keep working in low-connectivity conditions.

The full vision, including SOS, geo-fenced alerts and AI-assisted emergency call analysis, is written up in [`MadadSetu/README.md`](MadadSetu/README.md).

## 📱 What's in this repo

The **Android client** in [`MadadSetu/`](MadadSetu), built with Kotlin and Jetpack Compose:

| Screen | Purpose |
|---|---|
| **Onboarding** | Introduces the app and its roles |
| **Home** | Main entry point and quick actions |
| **Map** | Google Maps view (Maps Compose) for incidents and places |
| **Status** | Status of requests and the user's situation |
| **Network** | Connectivity view for low-network situations |

> 🚧 This is a hackathon prototype in active development. The backend and AI features described in the vision document are planned work.

## 🚀 Run it

1. Open `MadadSetu/` in **Android Studio**.
2. Add a Google Maps API key in your local configuration (never commit it).
3. Build and run:

```bash
git clone https://github.com/bluedorsey/BIT_sindri_hackathon-.git
cd BIT_sindri_hackathon-/MadadSetu
./gradlew assembleDebug
```

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:fca5a5,50:dc2626,100:7f0000&height=100&section=footer" alt="footer" width="100%"/>

<sub>Coordination saves lives. 🛟</sub>

</div>

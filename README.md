# Chartline Health

Chartline is a free, open source personal health record app. It keeps a person's labs, visits, medications and history in one place, watches lab trends over time, and lets the person decide exactly who can see what. It is meant for anyone who wants to use it: patients managing a long illness (for example, people going through cancer care), families, clinics, and community or employer groups.

This repository has two versions of the same app:

- `ChartLine/`: the original iOS app in SwiftUI. Open `ChartLine.xcodeproj` in Xcode and run the `ChartLine` scheme on an iOS simulator.
- `react-native/`: a port in Expo and TypeScript that runs on iOS, Android and the web. See [react-native/README.md](react-native/README.md).

Screenshots are in `shots/`.

## What it does

- **Overview:** a summary of the person's record and anything that needs attention.
- **Records:** labs, visits, medications and history, with a "viewing as" switch that shows what each person you share with can see.
- **Consent:** choose which kinds of data each doctor, pharmacy, group or researcher can see, with a log of every access.
- **Care:** flags lab values that are trending the wrong way (fit across every reading, not just the latest) and tracks follow-up visits.
- **Share with a doctor:** builds a health report you preview before sending.
- **Employer view:** a de-identified summary for an employer or other group that sponsors the app, with small groups hidden so no one can be singled out.

## Demo data is synthetic

Every patient, provider, employer and number in this app is made up. No real person's health information is included. The app does not connect to any real lab, clinic or health record system yet.

## Important notes

- **Not a medical device.** This app is not cleared or approved by the FDA or any other regulator. It does not diagnose, treat or give medical advice. Always talk to a qualified clinician about your health.
- **No warranty.** The software is provided "as is", without warranty of any kind. See [LICENSE](LICENSE).
- **Real health data.** This code has not been reviewed for HIPAA or any other privacy or security law. If you store or share real health information with it, you are responsible for doing that safely and legally.
- **Patents.** The MIT license covers this code only. It does not grant any rights under U.S. Patent No. 11,961,617, which is not owned by this project or its contributors. If your use might involve that patent, check with its owner first.
- **Name and logo.** The license covers the code, not the Chartline Health name or logo. If you ship your own version, please give it your own name.

## License

[MIT](LICENSE). Copyright (c) 2026 Michael Gibson and Chartline Health contributors.

Questions: chartlinehealth@protonmail.com

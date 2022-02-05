
# Getting Started

### Third-Party Dependencies

# Model and Engine

![System Engine Diagram](https://raw.githubusercontent.com/gty929/IMAGician/main/.github/images/System_Engine.png?token=GHSAT0AAAAAABMA6L6ONGCQ5UC6XR7TTQYGYQHBG4A)

The system contains an Android frontend application and a Python backend server, communicating via HTTPS.

To generate a new digital watermark, the user must register and log into an Author account. The app will then initiate a request to the backend server for a unique tag, and call the local steganography SDK to embed the tag in the image provided by the user. Meanwhile, the user may add custom messages to the watermark and encrypt them with a passcode. Finally, the app will upload the messages along with a secure checksum of the "stamped" image to the server, stored together with the tag.

The author may export the image and share it via any means. 

# APIs and Controller

# View UI/UX

# Team Roster 
> Alphabetized by last name. Each team member has made significant contribution to this project.
### Tianyao Gu
### Chenxi He
### Xueshen Liu
### Yu Pan
### Puchen Xu
### Yingzhuo Yu




# Getting Started

### Third-Party Dependencies

# Model and Engine
In this section, we overview the project's model & system architecture and introduce our solutions to several security concerns. 

![System Engine Diagram](https://raw.githubusercontent.com/gty929/IMAGician/main/.github/images/System_Engine.png?token=GHSAT0AAAAAABMA6L6ONGCQ5UC6XR7TTQYGYQHBG4A)

The system contains an Android frontend application and a Python backend server, communicating via HTTPS.

To generate a new digital watermark, a user must register and log into an Author account. The app will then request a unique tag from the backend server and invoke the local [steganography](https://en.wikipedia.org/wiki/Steganography) SDK to embed the tag in the image provided by the user. Meanwhile, the user may add custom messages to the watermark and encrypt them with a passcode. Before exporting the "stamped" image, the app will upload all the messages along with the image checksum, and pair them with the tag in the database.

Whoever receives the image, known as the Viewer, can retrieve the digital watermark without login. The app will extract the tag, query the server, and verify the image checksum.

Here we list the solutions to several cybersecurity concerns. Note that not all of them will be covered in the minimal viable product.
#### Can attackers invalidate the watermark by modifying some pixels / taking a screenshot / reformating / compressing / cropping the image?
It depends on the steganography algorithm. We intend to use a robust model based on machine learning to resist most modifications. For example, [StegaStamp](https://github.com/tancik/StegaStamp) can retrieve the embedded information from an image that is printed out and rescanned. More discussion about the steganography algorithms can be found [here](https://github.com/gty929/IMAGician/wiki/Steganographic-Algorithms).

#### Can attackers guess the tag of other users without access to the picture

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



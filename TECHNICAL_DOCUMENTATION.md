# Tech Deep Dive: Android Development(Kotlin+Firebase+XML)
**Written by:** Ocean Kesarwani/ LCI2025019

## The Hook: Why I Chose This Stack
By ditching traditional backend using Kotlin+Firebase combination I can focus entirely on user experience. Using Kotlin, it gives me a modern crash-resistent code and firebase handles everytjing from database to auth.

## Under the Hood: How it Works
The XML is used to create the user interface of the app, while Kotlin handles the logic part and firebase is the memory and stores all the data. When a user does anything, Kotlin sends the data to the cloud and firebase directly reflects those changes to every user in real-time.

## The Trade-offs: Pros and Cons
Pros: 
* Fast development
* No server maintenance
* Real time syncing
* Free of cost

Cons:
* Locked in Google's system
* Hard to handle complex data queries

## From Theory to Practice: Overcoming Roadblocks
I had to learn Kotlin Coroutines to keep the UI working while waiting for Firebase to respond. I also had to rethink data instead of complex joins, I learned to structure my JSON so the app can grab exactly what it needs in one go.


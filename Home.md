I started this project when I realized it was bs playing the board game "Game of the Generals" without a third person acting as the arbiter. 

Initially, I thought I needed to establish a connection thru WebRTC, but soon realized that it was all for video sharing and stuff like that. 
Using WebRTC was overkill for establishing such a simple connection between users, I thought. So, I ended up using firebase's firestore. 

My first milestone was being able to synchronize changes between two users of my app (namely the 'host' and the 'guest'). I ran into multiple problems implementing this but fortunately, I got things to work using firebase's onSnapshot. 

Next, I want to finally be able to have my users communicate through a channel wherein firebase is my signaling mechanism. 

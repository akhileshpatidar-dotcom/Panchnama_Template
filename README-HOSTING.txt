GITHUB PAGES PAR HOST KARNE KI VIDHI
=====================================

Is folder ki SAARI 7 files GitHub par upload karni hain :

  1. index.html                 (main app)
  2. manifest.json              (app ka naam + icon - Android install ke liye zaroori)
  3. sw.js                      (service worker - offline chalane ke liye zaroori)
  4. icon-192.png
  5. icon-512.png
  6. icon-maskable-512.png
  7. apple-touch-icon.png

STEPS
-----
1. github.com par free account banayein (agar nahi hai).
2. Right top "+" -> New repository.
      Repository name : panchnama
      Public select karein  ->  Create repository
3. Repo khulne par "uploading an existing file" link par click karein.
4. Upar likhi 7 files ko drag karke chhod dein (folder nahi, seedhe files).
      -> niche "Commit changes" dabayein.
5. Upar Settings -> left menu me Pages -> Branch : main , Folder : / (root)
      -> Save dabayein.
6. 1-2 minute baad wahi page par link aa jayega :
      https://<aapka-username>.github.io/panchnama/

ANDROID
-------
Us link ko Chrome me kholein. Neeche "Install App" ka peela button
apne aap aayega -> dabate hi home screen par icon ban jayega.
(Ya Chrome menu -> "Install app" / "Add to Home screen")

IPHONE
------
Us link ko SAFARI me kholein (Chrome me nahi).
Neeche Share button -> "Add to Home Screen" -> Add.
Home screen par icon ban jayega.

NOTE
----
Pehli baar khulne ke baad app offline bhi chalega (service worker cache).
Content update karna ho to sirf nayi index.html upload kar dein aur
sw.js me CACHE='panchnama-v1' ko 'panchnama-v2' kar dein.

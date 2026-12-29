IGYT BRANDING REPO - POORI GUIDE
================================

YE ZIP KIS LIYE HAI
-------------------
Google OAuth app ko Publish karne ke liye home page aur privacy policy
ke link chahiye hote hain. Ye repo wahi page deti hai, har channel ke
liye alag folder ke saath. Ek hi repo saare channel ke liye chalegi.

ZIP KE ANDAR KYA HAI
--------------------
index.html                  : main home page
privacy.html                : main privacy page
yt-channel1/                : pehle channel ke page, turant use kar sakte ho
yt-channel2/                : dusre channel ke page
yt-channel3/                : teesre channel ke page
template-yt-newchannel/     : naya YouTube channel jodne ke liye copy karo
template-insta-newchannel/  : naya Instagram channel ke liye copy karo
CHANNEL_LIST.txt            : channel ka record rakhne ke liye
README_HINDI.txt            : ye guide

STEP 1: GITHUB REPO BANAO
-------------------------
1. github.com par login karo.
2. New repository banao.
3. Repository name bilkul aisa rakho: USERNAME.github.io
   USERNAME ki jagah tumhara apna GitHub username.
4. Public select karo. README wala tick mat karo, files hum upload karenge.
5. Create repository dabao.

STEP 2: ZIP UPLOAD KARO
-----------------------
Dhyan do: zip file seedha GitHub par mat dalna, GitHub use extract
nahi karta.
1. Pehle PC par zip ko extract karo.
2. GitHub repo me Add file, phir Upload files par click karo.
3. Extract hue folder ke ANDAR ki saari files aur folder select karke
   drag karke dal do. Bahar wala ek extra folder mat dalna.
4. Check karo repo ke root me index.html dikh raha hai.
5. Commit changes dabao.

STEP 3: PAGES CHALU KARO
------------------------
1. Repo ke Settings me jao, left side Pages par click karo.
2. Source: Deploy from a branch. Branch: main. Folder: / (root). Save.
3. 1 se 2 minute ruko.
4. Browser me check karo:
   https://USERNAME.github.io/
   https://USERNAME.github.io/yt-channel1/
   https://USERNAME.github.io/yt-channel1/privacy.html

STEP 4: ABHI WALE CHANNEL KE LIYE NAAM KAISE LIKHNA HAI
-------------------------------------------------------
Sabse asan tareeka upload se PEHLE PC par hai:
1. yt-channel1 folder ka naam badal kar yt-TUMHARAHANDLE kar do.
   Example: handle @FitnessDaily hai to folder yt-fitnessdaily
   Niyam: chhote akshar, @ nahi, space nahi, dot ya underscore ki
   jagah hyphen.
2. Us folder ke index.html ko Notepad me kholo aur teen jagah badlo:
   igyt-channel1  ki jagah  igyt-TUMHARAHANDLE
   Channel 1      ki jagah  tumhare channel ka asli naam
   @channel1      ki jagah  @TUMHARAHANDLE
3. privacy.html me bhi igyt-channel1 aur Channel 1 badal do.
4. privacy.html me your-email@example.com ki jagah apna email dal do.
5. Phir upload karo.

Naam na bhi badlo to link chalega, naam sirf pehchan aur bharose ke
liye hai. Lekin badal lena behtar hai.

STEP 5: GOOGLE BRANDING ME KYA DALNA HAI
----------------------------------------
App name                : igyt-TUMHARAHANDLE
Application home page   : https://USERNAME.github.io/yt-TUMHARAHANDLE/
Privacy policy link     : https://USERNAME.github.io/yt-TUMHARAHANDLE/privacy.html
Authorized domain       : USERNAME.github.io
Terms of service        : khaali chhod do
Logo                    : mat lagao

Phir Save karo, Audience page par Publish App dabao.
Status In production aana chahiye.

STEP 6: NAYA CHANNEL JODNA HO TO
--------------------------------
1. PC par template-yt-newchannel folder ki copy banao.
2. Copy ka naam yt-NAYAHANDLE rakho.
3. index.html aur privacy.html me CHANNELHANDLE aur
   CHANNEL NAME YAHAN LIKHO wali jagah badal do.
4. GitHub repo me Add file, Upload files karke sirf ye naya folder
   upload karo.
5. Us channel ke Google project ki Branding me uske folder wale
   do link dal do. Authorized domain wahi purana rahega.

Instagram ke liye bhi yahi tareeka hai, template-insta-newchannel
copy karke folder ka naam insta-USERNAME rakho. Instagram token ke
liye ye page zaroori nahi hai, lekin privacy page chahiye ho to
kaam aayega.

SAAVDHANI
---------
Repo public hai. Isme token, secret ya password kabhi mat dalna.
Sirf ye page rahenge.

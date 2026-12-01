T-M Hospital and Kidney Dialysis Center - Website Package
==========================================================

FILES
  index.html          All pages (Home, About Us, Specialities, Health Check,
                      Online Report, Patient Stories, Career) in one file.
                      Pages switch with the menu (#home, #about, ...).
  css/style.css       All styles (colors, 3D effects, layout).
  js/script.js        All scripts (menu, page switching, slider, 3D effects,
                      Online Report accounts system, print / PDF / CSV).
  assets/images/      All logos, photos and icons.

HOW TO USE
  1. Unzip the folder and keep the structure as it is.
  2. Double-click index.html to open it in a browser.
  3. To put it online, upload the whole folder to any web hosting
     (the index.html file must stay in the top folder).

NOTES
  - LANGUAGE: the English / বাংলা buttons in the header switch the whole site.
    Bangla texts are in the I (dictionary) at the end of js/script.js.
    Person names and qualifications stay in English.
  - Google Fonts (Fraunces, Work Sans) and the PDF tool (jsPDF) load from
    the internet. Without internet the site still works with standard
    fonts, but "Download PDF" needs internet. "Print A4" works offline.
  - Online Report data is saved only in the browser on the computer where
    it was typed (localStorage). It is not shared between computers and
    there is no login. For real patient and finance records, a login and a
    database on a server are needed.
  - The Health Check and Career forms open a WhatsApp message with the
    typed details (number set by WA in js/script.js: 8801303269697).
    The sender presses Send in WhatsApp.
  - Theme colors: blue and white (see the top of css/style.css).

DOCTOR PROFILES
  Each doctor in "Our Specialist Doctors" has a View Profile button. The popup copies the doctor details from the page, so edit the doctor block in index.html and the popup updates itself.

  Dr. Sheikh Sadek Ali: the long Bangla article is stored in his block (class "dxp", hidden on the page) and shows in his View Profile popup. Other doctors can get the same by adding a div class="dxp" hidden with their text inside their block.
  Dr. Saiful Islam Rana also has his long Bangla article in a hidden dxp block (shown in his View Profile popup).
  Dr. S. H. Ajmal Hossain also has his long Bangla article in a hidden dxp block (shown in his View Profile popup).
  Dr. Mst. Mahmuda Akter Jahan also has her long Bangla article in a hidden dxp block (shown in her View Profile popup).

PATIENT RECOVERY STORIES PAGE: MD photo + message is the first block on that page (assets/images/mosharraf.jpg). The three sample story cards below it are placeholders.

STORY CARDS (Patient Stories page): each card is div.story with a hidden div.sx holding the full story; the Read more button opens it in a popup. To add a "View doctor profile" button, add data-doc="0" (0=Dr. Sadek Ali, 1=Dr. Rana, 2=Dr. Ajmal Hossain, 3=Dr. Mahmuda, in page order) to the card.

The Patient Stories page was removed on request. The Managing Director block was then also removed from the About Us page on request.

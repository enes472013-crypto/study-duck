# study-duck
study duck is made by an 13 year old boy with the dream of getting to a good high school in turkish he is constintly study and he made this app for people that is to lazy to study or doesnt know how to srudy it helps me so much it means a lot to me hope you enjoy it its all open source for both turkish and english 
turkish code:
from datetime import date
import json
from pathlib import Path
import random
import tkinter as tk
from tkinter import messagebox
import traceback

DATA_FILE = Path(__file__).with_name("calisma_programi_veri.json")
ERROR_LOG = Path(__file__).with_name("hata_kaydi.txt")

BG_MAIN = "#0B1120"
BG_HEADER = "#111827"
BG_CARD = "#1E293B"
BG_CARD_HOVER = "#263349"
BG_CARD_DONE = "#112921"
BORDER_DEFAULT = "#334155"
BORDER_DONE = "#22C55E"
ACCENT_GREEN = "#22C55E"
ACCENT_GREEN_DARK = "#16A34A"
TEXT_PRIMARY = "#F8FAFC"
TEXT_SECONDARY = "#CBD5E1"
TEXT_MUTED = "#94A3B8"
TEXT_DONE = "#86EFAC"
DANGER = "#EF4444"

FONT_FAMILY = "Segoe UI"

VIDEO_STOPS = [
    (
        "1",
        "\"Pazartesiyi Bekleme\" - Yeni Başlangıç Etkisi",
        "Kusursuz planı, yeni haftayı ya da çıkartmalı defteri bekleme. Şu an, olduğun yerde sadece 1 soru çözerek kendi yeni başlangıcını yap.",
    ),
    (
        "2",
        "\"8 Saat Sözü Verme\" - Planlama Yanılgısı",
        "Beynin geleceği planlarken abartır. Kendine keşiş planları yazma; hedefini yarıya, sonra tekrar yarıya böl (8 saat -> 4 saat -> 2 saat).",
    ),
    (
        "3",
        "\"Çirkin Zafer & Yeşil Tik\" - İlerleme İlkesi",
        "Motivasyon işten önce değil, küçük bir ilerlemeden sonra gelir. Bugün bitirebileceğin en küçük 'çirkin zaferi' seç ve tabloya kocaman bir tik at.",
    ),
    (
        "4",
        "\"Yarıda Bırak & Duvara Anlat\" - Zeigarnik Etkisi",
        "Sarı fosforlu kalemi bırak, sayfayı duvara sesli anlat. Bitirirken temiz bir sonda durma; bir sonraki sorunun ortasında bırak ki yarın beynin tamamlamak için kaşınsın.",
    ),
    (
        "5",
        "\"Yatakta Çalışma\" - Alışkanlık Kesintisi",
        "Yatağın beyninde 'dinlenme ve telefon' otomatiğine bağlıdır. Daha önce hiç tembellik etmediğin tek bir yer seç ve orayı sadece çalışmaya ayır.",
    ),
    (
        "6",
        "\"Zincir Kırıldı Diye Bırakma\" - 'Battı Balık' Etkisi",
        "1-3 gün aksatman bütün dönemi çöpe atman demek değil. Suçlulukla pes etmek yerine hemen oturup tek bir çirkin zafer kazan ve zinciri yeniden yak.",
    ),
    (
        "7",
        "\"Gelecekteki Ben\" - Gelecek Benlik Sürekliliği",
        "Beynin 3 yıl sonraki seni bir yabancı gibi görür. Ona 'sen halledersin' deme; kısa bir not yaz, cevabını oku ve hemen 1 soru çöz.",
    ),
]

DEFAULT_ITEMS = [
    {
        "id": 1,
        "label": "0-1 dakika arasında 1 soruyu çözüp doğru yapmak",
        "category": "Çirkin Zaferler",
        "checked": False,
    },
    {
        "id": 2,
        "label": "Pazartesiyi beklemeden şu an sadece 1 alıştırma çözmek",
        "category": "Çirkin Zaferler",
        "checked": False,
    },
    {
        "id": 3,
        "label": "Sarı fosforlu kalemsiz 1 sayfayı kendi cümlelerinle özetlemek",
        "category": "Çirkin Zaferler",
        "checked": False,
    },
    {
        "id": 4,
        "label": "Öğrendiğin konuyu duvara yüksek sesle anlatmak",
        "category": "Odak ve Sistem",
        "checked": False,
    },
    {
        "id": 5,
        "label": "Bir sonraki soruyu bilerek yarıda bırakmak (yarın kolay başlamak için)",
        "category": "Odak ve Sistem",
        "checked": False,
    },
    {
        "id": 6,
        "label": "Yatak yerine sadece çalışmaya ayrılmış bir mekanda oturmak",
        "category": "Odak ve Sistem",
        "checked": False,
    },
    {
        "id": 7,
        "label": "Planı yarıya bölüp gerçekçi süreyi (örn. 2 saat) tamamlamak",
        "category": "Odak ve Sistem",
        "checked": False,
    },
]

FUTURE_MESSAGES = [
    "kanka valla şu an o kitabı açmak ölüm gibi geliyo biliyorum ama 1 soru çözüp bırak, gerisi zaten geliyo.",
    "bak 3 sene sonradan yazıyorum, o fosforlu kalemi elinden bırak artık. sayfayı sarıya boyayınca beynine girmiyo maalesef.",
    "şu an yatakta uzanıp telefon kaydırıyosan hemen kalk. yatak uyuma yeri, ders çalışma değil.",
    "duvara anlatırken kendini biraz deli gibi hissediyosun di mi? devam et, sınavda o duvara anlattıkların kurtardı bizi.",
    "bugün hiç havanda değilsen sadece 0-1 dakikalık tek bir soru çöz. 'saçma zafer' de geç, sıfırdan iyidir.",
    "yarın sıfırdan başlarım yalanını kaç kere söyledik hatırlamıyorum bile. bugün yamuk yumuk başla yeter.",
    "kanka 8 saat çalışıcam diye kendini kandırma yine. 1-2 saat adam gibi çalış, sonra ne yapıyosan yap.",
    "dün çalışmadın diye bütün haftayı yakma. 'battı balık yan gider' kafasına girme, 1 tik at devam et.",
    "şunu bil: motivasyon oturunca geliyo, oturmadan önce değil. önce 5 dakika başla.",
    "telefonu başka odaya koy. valla 20 dakika bakmasan dünya dönmeye devam ediyo, test edildi onaylandı.",
    "bugün sadece 1 sayfayı kendi cümlelerinle özetle. kitaba baka baka okumaktan 10 kat daha iyi.",
    "bir soruyu çözdükten sonra tam bitirmeden bırakma demiyorum, bir sonrakinin yarısında kalk ki yarın başlaması kolay olsun.",
    "kanka çalışma masandan sıkıldıysan salona geç, balkona geç, kütüphaneye git. aynı yerde pineklemek beyni kapatıyo.",
    "şu an 'ne gerek var ya' dediğin o 15 dakikalık çalışma var ya, ilerde bize haftalar kazandırdı haberin olsun.",
    "yanlış yaptığın soruya sinirlenip kitabı kapatma. o yanlışı bugün öğrenmezsen sınavda yine karşımıza çıkıyo.",
    "ben şu an rahatım çünkü sen bugün o 1 tane çirkin zaferi atlamadın. hadi kalk bir tik daha at.",
    "saat kaç olursa olsun 'bugün geçti artık' deme. yatmadan önce 2 soru çözsen bile kardır.",
    "kahveni çayını al, arkaya sözsüz bir şeyler aç, işkence çekiyomuş gibi değil keyif almaya çalışarak otur.",
    "mükemmel plan yapmaya çalışırken 2 saat kaybediyosun, yapma. elindeki ilk konudan başla gitsin.",
    "şu an izlediğin boş videoyu kapat. 3 yıl sonra o videonun adını bile hatırlamayacaksın ama bugünkü çalışmanı hatırlayacaksın.",
    "kanka cidden zor değil, sadece ilk 3 dakika sıkıcı. o 3 dakikayı atlatınca zaten akıp gidiyo.",
    "bugün zincirin kırıldıysa dert etme. kalk 1 soru çöz, yeşil tiki geri koy, olay kapansın.",
    "notların çirkin olmuş, yazın bozulmuş boş ver. önemli olan kafana girmesi, defterin instagrama çıkması değil.",
    "sadece 1 tane 60 saniyelik soru çöz ve doğru yap. o minik dopamin var ya, bütün günü kurtarıyo.",
    "yarınki kendine iyilik yapmak istiyosan bugün 10 dakika bile olsa bak şu konuya, bana yük etme.",
    "şu an çok yorgunum diyosan 15 dakikalık mini tur yap. tamamen boş geçmekten bin kat iyidir.",
    "arkadaşların geziyo diye moralini bozma, herkesin zamanı farklı. sen kendi tablonu doldurmaya bak.",
    "kanka eğer şu an 'birazdan başlarım' diyosan, o birazdan hiç gelmiyo. şu an aç.",
    "okuduğun yeri anlamadıysan kitabı kapat, sanki 10 yaşındaki birine anlatıyomuş gibi sesli anlat.",
    "bugün hiç yoksa 3 tane saçma zafer topla, yeter. kendini parçalamana gerek yok, istikrarlı ol yeter.",
    "gece 1'de 'yarın 6'da kalkıp 10 saat çalışıcam' yazma şu kağıda, ikimiz de biliyoruz uyuyacağını. gerçekçi ol.",
    "çalışma yerini değiştirince beynin 'aha yeni ortam' deyip uyanıyo. dene bak cidden işe yarıyo.",
    "bir soruyu yanlış yapınca 'ben yapamıyorum' moduna girme. yapamadığın için çalışıyosun zaten.",
    "şu an üşendiğin o 20 sayfa var ya, yarım saatte bitiyo aslında. gözünde büyütme.",
    "bak cidden söylüyorum, küçük tikler birike birike dağ oluyo. bugün 1 tik bile atsan kardasın.",
    "eline sarı fosforlu kalem alırsan elimden gelip alırım o kalemi. kalemle çizme, kenara soru işareti koy, not yaz.",
    "dersin başında 10 dakika sıkılman çok normal, beynin direniyo. direnci kır, devam et.",
    "kanka bugün çok mu dağınıksın? masayı 2 dakikada topla, suyu yanına koy, öyle otur. kafa da toplanıyo.",
    "her şeyi tek günde bitiremezsin, zaten bitirmen de gerekmiyo. bugünün parçasını al yeter.",
    "sınav gecesi sabahlamamak için bugün şu 1 saati ver. sabahlayan halimizi hatırlamak istemezsin.",
    "telefona gelen bildirime bakma, dünya yanmıyo. 25 dakika sonra bakarsın.",
    "şu an 'keşke geçen hafta başlasaydım' diyosun di mi? haftaya da bugün için aynısını deme işte.",
    "bir konuyu gerçekten öğrenmek istiyosan önce kendi kendine test yap, sonra eksiğine bak.",
    "bugün sadece 1 tane zor sorunun çözümünü sonuna kadar anla. 10 tane kolay soru çözmekten iyidir.",
    "kanka bak ben 3 yıl sonradan söylüyorum, o pes etmediğin akşamlar yüzünden şu an buradayız.",
    "hiçbir şey yapasın yoksa bile defteri açıp başlığı at, ilk cümleyi oku. gerisi gelmezse kapatırsın.",
    "kendini başkalarının 8 saatlik çalışma videolarıyla kıyaslama. senin 1 saatlik odaklı çalışman yeter.",
    "duvarla konuşmak garip geliyo olabilir ama sessiz okuyunca aklın başka yere uçuyo, sesli olunca kaçamıyo.",
    "bugün sadece 2 tane saçma zafer tikle, üstüne ne koyarsan bonus olsun.",
    "çalışmaya başlamadan önce 'ne kadar kaldı' diye sayma, sadece önündeki 1 sayfaya bak.",
    "yatakta ders çalışılmaz kanka, 5 dakika sonra gözlerin kapanıyo. kalk masaya ya da mutfağa geç.",
    "dün çok iyi çalıştın diye bugün tamamen salma, tempoyu düşük de olsa koru.",
    "bir soruyu 0-1 dakikada çözüp doğru çıkardığında o anki sevinci küçümseme, tablo bunun için var.",
    "bugün aklın çok doluysa 3 dakika hiçbir şeye bakmadan otur, sonra en kolay yerden başla.",
    "kanka valla kimse doğuştan çalışkan değil, herkes kendini ufak ufak kandırıp alıştırıyo.",
    "eğer şu an bunu okuyup hala başlamadıysan, say 3-2-1 ve ilk soruyu aç. düşünme.",
    "planın yarım kaldıysa üzülme, yarım kalan plan hiç yapılmamış plandan iyidir.",
    "ders çalışmayı sevmiyorum deme, sevilecek bir tarafını bul: yeni bir şey çözünce gelen o rahatlık gibi.",
    "bugün 1 saatlik çalışmayı ikiye böl: 30 dk yap, 10 dk nefes al, 30 dk daha yap. mis gibi.",
    "kendi kendine yarışma başlat: şu 5 soruyu kaç dakikada temiz çözerim de, süre tut.",
    "sadece video izleyip 'çalıştım' sanma. videoyu durdur, kendin çözmeyi dene.",
    "bugün kendini çok zorlama ama tamamen de boş geçme. 1 tik kuralını unutma.",
    "3 yıl sonraki halin şu an sana güveniyo, 'bugün de halleder o' diyo. boşa çıkarma.",
    "bazen en büyük zafer telefonu eline almamak oluyo. 30 dk dokunma, git kendine bir tik at.",
    "eski konulara dönmekten korkma, unutman normal. 10 dakikalık tekrar her şeyi yerine oturtur.",
    "kanka şu an ertelediğin iş büyüyüp canavar olmuyo, sadece senin gözünde büyüyo. dokununca küçülüyo.",
    "bugün bir değişiklik yap ve evin en alakasız köşesinde 20 dakika çalış. beynin şaşırsın.",
    "yanlış defteri tutmak zorunda değilsin ama yanlış yaptığın soruya ertesi gün bir daha bak.",
    "kendine çok yüklenme, makine değilsin. ama bahane de üretme, aradaki ince çizgiyi koru.",
    "şu an 15 dakika çalışsan, akşam yastığa başını koyduğunda içindeki o vicdan azabı olmayacak.",
    "her gün aynı performansı beklemek saçmalık. kötü günde de yarım vitesle devam et.",
    "kanka valla kimse senin yerine girmeyecek o sınava, o yüzden bugün küçük de olsa bir taş koy üstüne.",
    "çalışırken aklına alakasız bir şey gelirse kağıda yaz, sonra bakarsın. şimdi derse dön.",
    "bir konuyu bitirince hemen kutlama yapma, sonraki konudan 2 satır oku öyle bırak.",
    "bugün motivasyonun sıfır mı? harika, demek ki disiplini test etme günü. 1 soru çöz.",
    "sarı kalemle altını çizdikçe sanat eseri çıkıyo ortaya ama sınavda resim sormuyolar kanka.",
    "duvara anlatırken takıldığın yeri yakaladın mı? işte tam orası altın madeni, oraya çalış.",
    "bazen sadece 1 tane soru çözmek bütün haftanın gidişatını değiştiriyo, ciddiyim.",
    "sosyal medyada 10 dakika bakayım deyip 1 saat kaybetme. ödülü çalışmanın sonuna koy.",
    "kanka bugün hiç havamda değilim cümlesi tuzak. havada olmayı beklersen ay biter.",
    "kendini ödüllendir ama önce işi bitir. tikini at, sonra ne izliyosan izle.",
    "bugünkü hedefini yarıya düşür. 4 saat yerine 2 saat yaz ama o 2 saati gerçekten yap.",
    "bir soruyu çözemeyince hemen cevaba atlama, 2 dakika daha uğraş. beyin o sırada gelişiyo.",
    "3 yıl sonra dönüp baktığında 'iyi ki o gün pes etmemişim' diyeceğin günlerden biri bugün.",
    "kanka çayını tazele, masayı sil, yeni bir sayfa aç. ama lütfen 10 dakika sonra değil şimdi.",
    "bugün sadece 10 tane kelime veya kavram ezberle, duvara tekrar et, bitti gitti.",
    "zincirin 1 gün koptu diye 10 günlük emeğini çöpe atma. kaldığın yerden devam.",
    "başkalarının ne kadar hızlı gittiğine bakma, senin yönün doğru olsun yeter.",
    "şu an elindeki işi 5 dakikalık parçalara böl. sadece ilk 5 dakikayı yapmaya söz ver.",
    "bazen çalışmak istememenin sebebi konunun zor olması değil, masanın dağınık olması oluyo.",
    "gece geç saatlere kadar sürünme, gündüz 1 saat verimli çalışıp gece adam gibi uyu.",
    "kanka bugün tek bir saçma zafer bile seni dünden daha iyi bir yere koyuyo, unutma.",
    "konuyu okuduktan sonra kitabı ters çevir, boş kağıda aklında kalan 3 şeyi yaz.",
    "eğer bugün çok yorulduysan sadece kolay bir test çöz ve tikini at. ritmi bozma.",
    "herkesin 'yarın başlarım' dediği günler var ama kazananlar 'bugün az da olsa yaptım' diyenler.",
    "bak cidden söylüyorum, 1 yıl sonra bugünkü dertlerin komik gelecek, ama çalışma alışkanlığın kalacak.",
    "telefonu sessize al, ters çevir. 20 dakika sonra hala yerinde duruyo olacak.",
    "bir arkadaşınla 'şu konuyu 3 dakikada sana anlatayım mı' de, anlatırken kendin öğrenirsin.",
    "bugün sadece 1 sayfayı gerçekten anlayarak geç. 20 sayfayı boş boş okumaktan iyidir.",
    "kanka üşenmek çok normal, ben de hala üşeniyorum bazen ama ilk adımı atınca geçiyo.",
    "çirkin zafer tablosunu boş bırakma. ne kadar küçük olursa olsun yaz ve tikle.",
    "sabah kalktığında ilk iş telefona bakma, elini yüzünü yıka, 10 dakika bir şeye göz gezdir.",
    "şu an yaptığın her küçük tekrar, ilerdeki stresini yarı yarıya azaltıyo.",
    "kafan çok karışıksa konuyu küçük başlıklara böl, her başlığı tek tek duvara anlat.",
    "bugün yanlış yaptığın her soru aslında sınavda doğru yapacağın bir sorunun provası.",
    "kendine 'ben tembelim' etiketini yapıştırma. tembel değilsin, sadece başlama eşiğin yüksek. o eşiği küçült.",
    "5 dakikalık zamanlayıcı kur, 5 dakika bitince istersen bırak. genelde bırakmıyosun zaten.",
    "kanka kütüphaneye ya da sessiz bir kafeye gitmek bazen tek başına %50 odak artırıyo.",
    "bugün kendine bir iyilik yap ve yatmadan önce yarın çözeceğin ilk soruyu masanın üstüne açık bırak.",
    "planlar bozulmak içindir, önemli olan bozulunca tamamen bırakmamak.",
    "şu an 1 soru çözersen bugünü kurtarırsın, 5 soru çözersen haftayı kurtarırsın.",
    "eski notlarını temize çekmekle vakit kaybetme, direkt soru çözmeye geç.",
    "kanka bak cidden kimse mükemmel değil, herkes yarım yamalak başlayıp yolda düzeltiyo.",
    "bugün en zorlandığın dersten sadece 15 dakika bak, sonra sevdiğin derse geç.",
    "kendine verdiğin küçük sözleri tutunca kendine saygın artıyo, o his için bile değer.",
    "şu an o koltuktan kalkıp masaya oturmak dünyadaki en zor şey gibi geliyo ama 10 saniye sürüyo.",
    "her gün 100 üzerinden 100 performans veremezsin, bazen 20 vermek de zaferdir.",
    "bugün 1 konuyu bitirmek zorunda değilsin, yarısını anla, kalanını yarına bırak.",
    "duvara anlatırken sesini biraz yükselt, uyku sersemliği anında gidiyo.",
    "kanka telefonu elinden bırakalı 1 dakika olduysa bile bu bir başlangıç, devamını getir.",
    "sınavı ya da hedefi düşünüp panik olma, sadece bugünkü tikine odaklan.",
    "bazen 10 dakika yürüyüp gelmek, masada 1 saat boş boş oturmaktan daha çok işe yarıyo.",
    "bugün kaç tik attın bilmiyorum ama 0 olmasın yeter. 1 tane bile olsa at.",
    "3 yıl sonraki halin şu an kahvesini içip 'iyi ki o gün devam etmişiz' diyo, bozma bunu.",
    "ders çalışırken su içmeyi unutma, kafa susuz kalınca odak hemen dağılıyo.",
    "kanka bugün hiç kimseye bir şey kanıtlamak zorunda değilsin, sadece kendi tablona 1 tik at.",
    "zorlandığın yerde mola ver ama molada telefona gömülme, pencereden dışarı bak.",
    "bir soruyu çözdüğünde neden doğru olduğunu da bil, şans eseri doğru çıktıysa tekrar bak.",
    "bugün başlaman için pazartesiye, ayın birine ya da yeni yıla ihtiyacın yok. bugün gayet iyi bir gün.",
    "eğer şu an kafan çok doluysa 5 dakika derin nefes al, sonra sadece tek bir maddeye odaklan.",
    "kanka ben senin geleceğinim, bana güven: şu an vereceğin yarım saat ilerde altın değerinde.",
    "bugün sadece 1 tane 'saçma zafer' ekle ve tikle, gerisi kendiliğinden gelir.",
    "sürekli 'acaba yetişir mi' diye düşünmek zaman çalıyo, düşünmeyi bırakıp 1 soru çöz.",
    "masanda sadece o an çalıştığın kitap ve kalem olsun, kalabalık gözünü yoruyo.",
    "bugün bir şeyi yarım bıraktıysan suçluluk duyma, yarın tam oradan devam etmek çok kolay olacak.",
    "kanka hadi kalk, 1 dakika içinde 1 soru çözüp doğru yapma şovunu başlat.",
    "kimse senin gizli gizli ne kadar uğraştığını görmüyo ama sonuçlar herkesin önünde olacak.",
    "bugün kendine kızma, sadece 'hadi bir 10 dakika deneyelim' de ve otur.",
    "fosforlu kalemleri çekmeceye kaldır, bugün sadece kurşun kalemle boğuşuyoruz.",
    "bugünkü küçük adımın yarınki büyük rahatlığının temeli, ciddiye al ama kasma.",
    "kanka valla çok az kaldı, şu dönemi dişini sıkıp sistemli atlatırsan sonrası çok rahat.",
    "şu an sıkılıyosan doğru yoldasın, beyin yeni bir şey öğrenirken sıkılır.",
    "bugün kendi kendine bir kıyak geç ve 20 dakika erken başla, akşamın tamamen sana kalsın.",
    "unuttum diye panikleme, tekrar ede ede taş gibi oturuyo yerine.",
    "kanka son kez söylüyorum: yataktan çık, suyu al, masayı değiştir, 1 tik at. bu kadar basit.",
]

PLACEHOLDER_TEXT = "Yeni bir küçük zafer yaz (örn. 15 dk telefonsuz kaldım)..."


class CalismaProgramiApp:
    def __init__(self, root: tk.Tk) -> None:
        self.root = root
        self.root.title("Çalışma Programı")
        self.root.geometry("720x720")
        self.root.minsize(560, 560)
        self.root.configure(bg=BG_MAIN)

        self.data = self.load_data()
        self.ensure_today_message()

        self.active_tab = "wins"
        self.tab_buttons: dict[str, tk.Button] = {}
        self.tab_frames: dict[str, tk.Frame] = {}
        self.selected_category = "Çirkin Zaferler"

        self.build_ui()
        self.switch_tab("wins")
        self.render_items()
        self.update_stats()

    def load_data(self) -> dict:
        if DATA_FILE.exists():
            try:
                with DATA_FILE.open("r", encoding="utf-8") as f:
                    loaded = json.load(f)
                if isinstance(loaded, dict) and "items" in loaded:
                    loaded.setdefault("total_ticks", 0)
                    loaded.setdefault("streak_days", 0)
                    loaded.setdefault("seen_message_indices", [])
                    loaded.setdefault("last_message_date", "")
                    loaded.setdefault("today_message_index", 0)
                    loaded.setdefault("today_user_reply", "")
                    return loaded
            except (json.JSONDecodeError, OSError):
                pass
        return {
            "total_ticks": 0,
            "streak_days": 0,
            "seen_message_indices": [],
            "last_message_date": "",
            "today_message_index": 0,
            "today_user_reply": "",
            "items": [dict(item) for item in DEFAULT_ITEMS],
        }

    def save_data(self) -> None:
        with DATA_FILE.open("w", encoding="utf-8") as f:
            json.dump(self.data, f, ensure_ascii=False, indent=2)

    def ensure_today_message(self) -> None:
        today_str = date.today().isoformat()
        if self.data.get("last_message_date") == today_str:
            idx = self.data.get("today_message_index", 0)
            if 0 <= idx < len(FUTURE_MESSAGES):
                return

        seen = [
            i
            for i in self.data.get("seen_message_indices", [])
            if 0 <= i < len(FUTURE_MESSAGES)
        ]
        available = [i for i in range(len(FUTURE_MESSAGES)) if i not in seen]

        if not available:
            seen = []
            available = list(range(len(FUTURE_MESSAGES)))

        chosen = random.choice(available)
        seen.append(chosen)

        self.data["seen_message_indices"] = seen
        self.data["last_message_date"] = today_str
        self.data["today_message_index"] = chosen
        self.data["today_user_reply"] = ""
        self.save_data()

    def build_ui(self) -> None:
        header = tk.Frame(self.root, bg=BG_HEADER, padx=24, pady=18)
        header.pack(fill="x")

        title_row = tk.Frame(header, bg=BG_HEADER)
        title_row.pack(fill="x")

        tk.Label(
            title_row,
            text="Çalışma Programı",
            font=(FONT_FAMILY, 17, "bold"),
            fg=TEXT_PRIMARY,
            bg=BG_HEADER,
        ).pack(side="left")

        badges_row = tk.Frame(header, bg=BG_HEADER)
        badges_row.pack(fill="x", pady=(10, 12))

        self.today_badge = self._make_badge(badges_row, "#1E293B", TEXT_PRIMARY)
        self.streak_badge = self._make_badge(badges_row, "#1E293B", "#FBBF24")
        self.total_badge = self._make_badge(badges_row, "#112921", TEXT_DONE)

        self.progress_canvas = tk.Canvas(
            header,
            height=8,
            bg="#1E293B",
            highlightthickness=0,
        )
        self.progress_canvas.pack(fill="x")
        self.progress_canvas.bind("<Configure>", lambda _e: self.draw_progress())

        nav_bar = tk.Frame(self.root, bg=BG_MAIN, padx=24, pady=12)
        nav_bar.pack(fill="x")

        pill_container = tk.Frame(nav_bar, bg=BG_HEADER, padx=4, pady=4)
        pill_container.pack(anchor="w")

        tabs = [
            ("wins", "Zaferler"),
            ("stops", "7 Duraklı Sistem"),
            ("future", "Gelecekteki Ben"),
        ]
        for key, text in tabs:
            btn = tk.Button(
                pill_container,
                text=text,
                font=(FONT_FAMILY, 9, "bold"),
                relief="flat",
                bd=0,
                padx=14,
                pady=7,
                cursor="hand2",
                command=lambda k=key: self.switch_tab(k),
            )
            btn.pack(side="left", padx=2)
            self.tab_buttons[key] = btn

        self.content_area = tk.Frame(self.root, bg=BG_MAIN)
        self.content_area.pack(fill="both", expand=True, padx=24, pady=(0, 16))

        self.tab_frames["wins"] = tk.Frame(self.content_area, bg=BG_MAIN)
        self.tab_frames["stops"] = tk.Frame(self.content_area, bg=BG_MAIN)
        self.tab_frames["future"] = tk.Frame(self.content_area, bg=BG_MAIN)

        self.build_wins_tab(self.tab_frames["wins"])
        self.build_stops_tab(self.tab_frames["stops"])
        self.build_future_tab(self.tab_frames["future"])

    def _make_badge(self, parent: tk.Frame, bg: str, fg: str) -> tk.Label:
        lbl = tk.Label(
            parent,
            text="",
            font=(FONT_FAMILY, 9, "bold"),
            fg=fg,
            bg=bg,
            padx=10,
            pady=4,
        )
        lbl.pack(side="left", padx=(0, 8))
        return lbl

    def switch_tab(self, key: str) -> None:
        self.active_tab = key
        for tab_key, frame in self.tab_frames.items():
            frame.pack_forget()
            btn = self.tab_buttons[tab_key]
            if tab_key == key:
                btn.configure(bg=ACCENT_GREEN_DARK, fg="#FFFFFF", activebackground=ACCENT_GREEN_DARK)
            else:
                btn.configure(bg=BG_HEADER, fg=TEXT_MUTED, activebackground=BG_CARD)
        self.tab_frames[key].pack(fill="both", expand=True)

    def build_wins_tab(self, parent: tk.Frame) -> None:
        add_card = tk.Frame(
            parent,
            bg=BG_CARD,
            padx=10,
            pady=8,
            highlightbackground=BORDER_DEFAULT,
            highlightthickness=1,
        )
        add_card.pack(fill="x", pady=(0, 10))

        self.new_entry = tk.Entry(
            add_card,
            font=(FONT_FAMILY, 10),
            bg=BG_CARD,
            fg=TEXT_MUTED,
            insertbackground=TEXT_PRIMARY,
            relief="flat",
            bd=0,
        )
        self.new_entry.insert(0, PLACEHOLDER_TEXT)
        self.new_entry.pack(side="left", fill="x", expand=True, ipady=4, padx=(4, 8))
        self.new_entry.bind("<FocusIn>", self._clear_placeholder)
        self.new_entry.bind("<FocusOut>", self._restore_placeholder)
        self.new_entry.bind("<Return>", lambda _e: self.add_custom_win())

        self.cat_toggle_btn = tk.Button(
            add_card,
            text=self.selected_category,
            font=(FONT_FAMILY, 9),
            bg=BG_HEADER,
            fg=TEXT_SECONDARY,
            activebackground=BG_CARD_HOVER,
            activeforeground=TEXT_PRIMARY,
            relief="flat",
            padx=10,
            pady=5,
            cursor="hand2",
            command=self.toggle_category_choice,
        )
        self.cat_toggle_btn.pack(side="left", padx=(0, 8))

        tk.Button(
            add_card,
            text="+ Ekle",
            font=(FONT_FAMILY, 9, "bold"),
            bg=ACCENT_GREEN_DARK,
            fg="#FFFFFF",
            activebackground=ACCENT_GREEN,
            activeforeground="#FFFFFF",
            relief="flat",
            padx=14,
            pady=5,
            cursor="hand2",
            command=self.add_custom_win,
        ).pack(side="left")

        list_wrap = tk.Frame(parent, bg=BG_MAIN)
        list_wrap.pack(fill="both", expand=True)

        self.wins_canvas = tk.Canvas(list_wrap, bg=BG_MAIN, highlightthickness=0)
        scrollbar = tk.Scrollbar(list_wrap, orient="vertical", command=self.wins_canvas.yview)
        self.items_frame = tk.Frame(self.wins_canvas, bg=BG_MAIN)

        self.items_frame.bind(
            "<Configure>",
            lambda _e: self.wins_canvas.configure(scrollregion=self.wins_canvas.bbox("all")),
        )
        win_id = self.wins_canvas.create_window((0, 0), window=self.items_frame, anchor="nw")
        self.wins_canvas.bind(
            "<Configure>",
            lambda e: self.wins_canvas.itemconfigure(win_id, width=e.width),
        )
        self.wins_canvas.configure(yscrollcommand=scrollbar.set)
        self.wins_canvas.bind_all("<MouseWheel>", self._on_mousewheel)

        self.wins_canvas.pack(side="left", fill="both", expand=True)
        scrollbar.pack(side="right", fill="y")

        footer = tk.Frame(parent, bg=BG_MAIN, pady=8)
        footer.pack(fill="x")

        tk.Label(
            footer,
            text="Her küçük zafer bir tik demektir.",
            font=(FONT_FAMILY, 9),
            fg=TEXT_MUTED,
            bg=BG_MAIN,
        ).pack(side="left")

        tk.Button(
            footer,
            text="Günü Bitir (Tikleri Sıfırla)",
            font=(FONT_FAMILY, 9, "bold"),
            bg=BG_CARD,
            fg=TEXT_SECONDARY,
            activebackground=BG_CARD_HOVER,
            activeforeground=TEXT_PRIMARY,
            relief="flat",
            padx=14,
            pady=6,
            cursor="hand2",
            command=self.reset_day,
        ).pack(side="right")

    def toggle_category_choice(self) -> None:
        if self.selected_category == "Çirkin Zaferler":
            self.selected_category = "Odak ve Sistem"
        else:
            self.selected_category = "Çirkin Zaferler"
        self.cat_toggle_btn.configure(text=self.selected_category)

    def _on_mousewheel(self, event: tk.Event) -> None:
        if self.active_tab == "wins":
            self.wins_canvas.yview_scroll(int(-1 * (event.delta / 120)), "units")
        elif self.active_tab == "stops":
            self.stops_canvas.yview_scroll(int(-1 * (event.delta / 120)), "units")

    def _clear_placeholder(self, _event: tk.Event) -> None:
        if self.new_entry.get() == PLACEHOLDER_TEXT:
            self.new_entry.delete(0, tk.END)
            self.new_entry.configure(fg=TEXT_PRIMARY)

    def _restore_placeholder(self, _event: tk.Event) -> None:
        if not self.new_entry.get().strip():
            self.new_entry.insert(0, PLACEHOLDER_TEXT)
            self.new_entry.configure(fg=TEXT_MUTED)

    def build_stops_tab(self, parent: tk.Frame) -> None:
        self.stops_canvas = tk.Canvas(parent, bg=BG_MAIN, highlightthickness=0)
        scrollbar = tk.Scrollbar(parent, orient="vertical", command=self.stops_canvas.yview)
        container = tk.Frame(self.stops_canvas, bg=BG_MAIN)

        container.bind(
            "<Configure>",
            lambda _e: self.stops_canvas.configure(scrollregion=self.stops_canvas.bbox("all")),
        )
        win_id = self.stops_canvas.create_window((0, 0), window=container, anchor="nw")
        self.stops_canvas.bind(
            "<Configure>",
            lambda e: self.stops_canvas.itemconfigure(win_id, width=e.width),
        )
        self.stops_canvas.configure(yscrollcommand=scrollbar.set)
        self.stops_canvas.pack(side="left", fill="both", expand=True)
        scrollbar.pack(side="right", fill="y")

        for num, title, desc in VIDEO_STOPS:
            card = tk.Frame(
                container,
                bg=BG_CARD,
                padx=14,
                pady=12,
                highlightbackground=BORDER_DEFAULT,
                highlightthickness=1,
            )
            card.pack(fill="x", pady=5)

            badge = tk.Label(
                card,
                text=num,
                font=(FONT_FAMILY, 10, "bold"),
                fg="#FFFFFF",
                bg=ACCENT_GREEN_DARK,
                width=3,
                pady=3,
            )
            badge.pack(side="left", anchor="n", padx=(0, 12), pady=2)

            text_col = tk.Frame(card, bg=BG_CARD)
            text_col.pack(side="left", fill="x", expand=True)

            tk.Label(
                text_col,
                text=title,
                font=(FONT_FAMILY, 10, "bold"),
                fg=TEXT_PRIMARY,
                bg=BG_CARD,
                anchor="w",
                wraplength=540,
                justify="left",
            ).pack(fill="x")

            tk.Label(
                text_col,
                text=desc,
                font=(FONT_FAMILY, 9),
                fg=TEXT_MUTED,
                bg=BG_CARD,
                anchor="w",
                wraplength=540,
                justify="left",
            ).pack(fill="x", pady=(4, 0))

    def build_future_tab(self, parent: tk.Frame) -> None:
        chat_shell = tk.Frame(
            parent,
            bg=BG_CARD,
            highlightbackground=BORDER_DEFAULT,
            highlightthickness=1,
        )
        chat_shell.pack(fill="both", expand=True)

        top_bar = tk.Frame(chat_shell, bg=BG_HEADER, padx=16, pady=12)
        top_bar.pack(fill="x")

        avatar = tk.Label(
            top_bar,
            text="3Y",
            font=(FONT_FAMILY, 10, "bold"),
            fg="#FFFFFF",
            bg=ACCENT_GREEN_DARK,
            width=4,
            pady=6,
        )
        avatar.pack(side="left", padx=(0, 12))

        info_col = tk.Frame(top_bar, bg=BG_HEADER)
        info_col.pack(side="left", fill="x", expand=True)

        tk.Label(
            info_col,
            text="Gelecekteki Ben (3 Yıl Sonra)",
            font=(FONT_FAMILY, 11, "bold"),
            fg=TEXT_PRIMARY,
            bg=BG_HEADER,
            anchor="w",
        ).pack(fill="x")

        seen_count = len(self.data.get("seen_message_indices", []))
        total_msgs = len(FUTURE_MESSAGES)
        tk.Label(
            info_col,
            text=f"çevrimiçi  -  bugünün mesajı ({seen_count}/{total_msgs} görüldü, tekrar yok)",
            font=(FONT_FAMILY, 8),
            fg=TEXT_DONE,
            bg=BG_HEADER,
            anchor="w",
        ).pack(fill="x")

        self.chat_body = tk.Frame(chat_shell, bg=BG_MAIN, padx=18, pady=18)
        self.chat_body.pack(fill="both", expand=True)

        tk.Label(
            self.chat_body,
            text=f"BUGÜN  -  {self.data['last_message_date']}",
            font=(FONT_FAMILY, 8, "bold"),
            fg=TEXT_MUTED,
            bg=BG_MAIN,
        ).pack(pady=(0, 14))

        msg_idx = self.data.get("today_message_index", 0)
        msg_text = FUTURE_MESSAGES[msg_idx]

        incoming_wrap = tk.Frame(self.chat_body, bg=BG_MAIN)
        incoming_wrap.pack(fill="x", anchor="w", pady=(0, 12))

        incoming_bubble = tk.Frame(
            incoming_wrap,
            bg=BG_CARD,
            padx=14,
            pady=12,
            highlightbackground=BORDER_DEFAULT,
            highlightthickness=1,
        )
        incoming_bubble.pack(anchor="w")

        tk.Label(
            incoming_bubble,
            text=msg_text,
            font=(FONT_FAMILY, 10),
            fg=TEXT_PRIMARY,
            bg=BG_CARD,
            wraplength=460,
            justify="left",
        ).pack(anchor="w")

        tk.Label(
            incoming_bubble,
            text="3 yıl sonradan gönderildi",
            font=(FONT_FAMILY, 8),
            fg=TEXT_MUTED,
            bg=BG_CARD,
        ).pack(anchor="e", pady=(6, 0))

        self.reply_container = tk.Frame(self.chat_body, bg=BG_MAIN)
        self.reply_container.pack(fill="x", anchor="e", pady=(4, 0))
        self._render_user_reply()

        input_bar = tk.Frame(chat_shell, bg=BG_HEADER, padx=12, pady=10)
        input_bar.pack(fill="x", side="bottom")

        self.reply_entry = tk.Entry(
            input_bar,
            font=(FONT_FAMILY, 10),
            bg=BG_CARD,
            fg=TEXT_PRIMARY,
            insertbackground=TEXT_PRIMARY,
            relief="flat",
            bd=0,
        )
        self.reply_entry.pack(side="left", fill="x", expand=True, ipady=7, padx=(4, 8))
        self.reply_entry.bind("<Return>", lambda _e: self.send_reply_to_future())

        tk.Button(
            input_bar,
            text="Gönder",
            font=(FONT_FAMILY, 9, "bold"),
            bg=ACCENT_GREEN_DARK,
            fg="#FFFFFF",
            activebackground=ACCENT_GREEN,
            activeforeground="#FFFFFF",
            relief="flat",
            padx=16,
            pady=6,
            cursor="hand2",
            command=self.send_reply_to_future,
        ).pack(side="right")

    def _render_user_reply(self) -> None:
        for widget in self.reply_container.winfo_children():
            widget.destroy()

        reply_text = self.data.get("today_user_reply", "").strip()
        if not reply_text:
            return

        bubble = tk.Frame(
            self.reply_container,
            bg=BG_CARD_DONE,
            padx=14,
            pady=10,
            highlightbackground=BORDER_DONE,
            highlightthickness=1,
        )
        bubble.pack(anchor="e")

        tk.Label(
            bubble,
            text=reply_text,
            font=(FONT_FAMILY, 10),
            fg=TEXT_PRIMARY,
            bg=BG_CARD_DONE,
            wraplength=440,
            justify="left",
        ).pack(anchor="w")

        tk.Label(
            bubble,
            text="Sen (gönderildi)",
            font=(FONT_FAMILY, 8),
            fg=TEXT_DONE,
            bg=BG_CARD_DONE,
        ).pack(anchor="e", pady=(4, 0))

    def send_reply_to_future(self) -> None:
        text = self.reply_entry.get().strip()
        if not text:
            return
        self.data["today_user_reply"] = text
        self.reply_entry.delete(0, tk.END)
        self.save_data()
        self._render_user_reply()

    def render_items(self) -> None:
        for widget in self.items_frame.winfo_children():
            widget.destroy()

        categories = ["Çirkin Zaferler", "Odak ve Sistem"]
        for category in categories:
            cat_items = [item for item in self.data["items"] if item["category"] == category]
            if not cat_items:
                continue

            tk.Label(
                self.items_frame,
                text=category.upper(),
                font=(FONT_FAMILY, 8, "bold"),
                fg=TEXT_MUTED,
                bg=BG_MAIN,
                anchor="w",
            ).pack(fill="x", pady=(10, 5))

            for item in cat_items:
                self._create_win_card(item)

    def _create_win_card(self, item: dict) -> None:
        checked = item["checked"]
        card_bg = BG_CARD_DONE if checked else BG_CARD
        border_col = BORDER_DONE if checked else BORDER_DEFAULT
        text_col = TEXT_DONE if checked else TEXT_PRIMARY
        lbl_font = (FONT_FAMILY, 10, "overstrike") if checked else (FONT_FAMILY, 10)

        card = tk.Frame(
            self.items_frame,
            bg=card_bg,
            padx=12,
            pady=10,
            highlightbackground=border_col,
            highlightthickness=1,
            cursor="hand2",
        )
        card.pack(fill="x", pady=4)

        circle = tk.Canvas(
            card,
            width=24,
            height=24,
            bg=card_bg,
            highlightthickness=0,
            cursor="hand2",
        )
        circle.pack(side="left", padx=(0, 12))

        if checked:
            circle.create_oval(2, 2, 22, 22, fill=ACCENT_GREEN, outline=ACCENT_GREEN)
            circle.create_line(
                7, 12, 11, 16, 17, 8, fill="#FFFFFF", width=2, capstyle="round", joinstyle="round"
            )
        else:
            circle.create_oval(2, 2, 22, 22, fill=card_bg, outline="#64748B", width=2)

        label = tk.Label(
            card,
            text=item["label"],
            font=lbl_font,
            fg=text_col,
            bg=card_bg,
            anchor="w",
            wraplength=500,
            justify="left",
            cursor="hand2",
        )
        label.pack(side="left", fill="x", expand=True)

        del_btn = tk.Button(
            card,
            text="X",
            font=(FONT_FAMILY, 9, "bold"),
            bg=card_bg,
            fg=TEXT_MUTED,
            activebackground=card_bg,
            activeforeground=DANGER,
            relief="flat",
            bd=0,
            padx=6,
            cursor="hand2",
            command=lambda item_id=item["id"]: self.delete_item(item_id),
        )
        del_btn.pack(side="right", padx=(8, 0))

        for widget in (card, circle, label):
            widget.bind("<Button-1>", lambda _e, item_id=item["id"]: self.toggle_item(item_id))
            if not checked:
                widget.bind(
                    "<Enter>",
                    lambda _e, c=card, cir=circle, lbl=label, btn=del_btn: self._set_card_bg(
                        c, cir, lbl, btn, BG_CARD_HOVER
                    ),
                )
                widget.bind(
                    "<Leave>",
                    lambda _e, c=card, cir=circle, lbl=label, btn=del_btn: self._set_card_bg(
                        c, cir, lbl, btn, BG_CARD
                    ),
                )

    def _set_card_bg(
        self,
        card: tk.Frame,
        circle: tk.Canvas,
        label: tk.Label,
        btn: tk.Button,
        color: str,
    ) -> None:
        card.configure(bg=color)
        circle.configure(bg=color)
        label.configure(bg=color)
        btn.configure(bg=color)

    def toggle_item(self, item_id: int) -> None:
        for item in self.data["items"]:
            if item["id"] == item_id:
                new_state = not item["checked"]
                if new_state:
                    self.data["total_ticks"] += 1
                item["checked"] = new_state
                break
        self.save_data()
        self.render_items()
        self.update_stats()

    def add_custom_win(self) -> None:
        text = self.new_entry.get().strip()
        if not text or text == PLACEHOLDER_TEXT:
            return
        next_id = max((item["id"] for item in self.data["items"]), default=0) + 1
        self.data["items"].append(
            {
                "id": next_id,
                "label": text,
                "category": self.selected_category,
                "checked": False,
            }
        )
        self.new_entry.delete(0, tk.END)
        self.save_data()
        self.render_items()
        self.update_stats()

    def delete_item(self, item_id: int) -> None:
        self.data["items"] = [item for item in self.data["items"] if item["id"] != item_id]
        self.save_data()
        self.render_items()
        self.update_stats()

    def reset_day(self) -> None:
        if not self.data["items"]:
            return
        done_today = sum(1 for item in self.data["items"] if item["checked"])
        if messagebox.askyesno(
            "Günü Bitir",
            "Bugünkü tikler sıfırlansın mı? En az 1 tik attıysan günlük zincirin +1 artar.",
        ):
            if done_today > 0:
                self.data["streak_days"] += 1
            for item in self.data["items"]:
                item["checked"] = False
            self.save_data()
            self.render_items()
            self.update_stats()

    def draw_progress(self) -> None:
        self.progress_canvas.delete("all")
        width = self.progress_canvas.winfo_width()
        total = len(self.data["items"])
        done = sum(1 for item in self.data["items"] if item["checked"])
        ratio = (done / total) if total > 0 else 0
        fill_width = int(width * ratio)
        if fill_width > 0:
            self.progress_canvas.create_rectangle(
                0, 0, fill_width, 8, fill=ACCENT_GREEN, outline=""
            )

    def update_stats(self) -> None:
        total = len(self.data["items"])
        done = sum(1 for item in self.data["items"] if item["checked"])
        self.today_badge.config(text=f"Bugün: {done}/{total}")
        self.streak_badge.config(text=f"Zincir: {self.data['streak_days']} gün")
        self.total_badge.config(text=f"Toplam Yeşil Tik: {self.data['total_ticks']}")
        self.draw_progress()


def main() -> None:
    try:
        root = tk.Tk()
        CalismaProgramiApp(root)
        root.mainloop()
    except Exception:
        err = traceback.format_exc()
        try:
            ERROR_LOG.write_text(err, encoding="utf-8")
        except OSError:
            pass
        try:
            messagebox.showerror("Başlatma Hatası", err)
        except Exception:
            pass
english code:
from datetime import date
import json
from pathlib import Path
import random
import tkinter as tk
from tkinter import messagebox
import traceback

DATA_FILE = Path(__file__).with_name("study_program_data.json")
ERROR_LOG = Path(__file__).with_name("error_log.txt")

BG_MAIN = "#0B1120"
BG_HEADER = "#111827"
BG_CARD = "#1E293B"
BG_CARD_HOVER = "#263349"
BG_CARD_DONE = "#112921"
BORDER_DEFAULT = "#334155"
BORDER_DONE = "#22C55E"
ACCENT_GREEN = "#22C55E"
ACCENT_GREEN_DARK = "#16A34A"
TEXT_PRIMARY = "#F8FAFC"
TEXT_SECONDARY = "#CBD5E1"
TEXT_MUTED = "#94A3B8"
TEXT_DONE = "#86EFAC"
DANGER = "#EF4444"

FONT_FAMILY = "Segoe UI"

VIDEO_STOPS = [
    (
        "1",
        "\"Stop Waiting for Monday\" - The Fresh Start Effect",
        "Stop waiting for a clean slate, a new week, or a perfect plan. Make your own fresh start right now by solving just 1 exercise.",
    ),
    (
        "2",
        "\"No 8-Hour Promises\" - The Planning Fallacy",
        "Your brain lies when it plans the future. Stop writing monk schedules; cut your plan in half, then in half again (8h -> 4h -> 2h).",
    ),
    (
        "3",
        "\"Ugly Win & Green Check\" - The Progress Principle",
        "Motivation shows up after you make progress, not before. Pick one tiny 'ugly win' you can actually finish today and tick it off.",
    ),
    (
        "4",
        "\"Leave It Halfway & Explain to the Wall\" - The Zeigarnik Effect",
        "Ditch the yellow highlighter and explain the page out loud to the wall. Stop halfway through the next problem so your brain itches to finish it tomorrow.",
    ),
    (
        "5",
        "\"Don't Study in Bed\" - Habit Discontinuity",
        "Your bed has an autopilot script for relaxing and scrolling. Pick one spot where you have never been lazy and use it only for studying.",
    ),
    (
        "6",
        "\"Don't Quit Over a Broken Chain\" - The What-The-Hell Effect",
        "Skipping 1-3 days doesn't ruin the whole semester. Instead of throwing everything away out of guilt, sit down for one ugly win and restart the chain.",
    ),
    (
        "7",
        "\"Future Me\" - Future Self-Continuity",
        "Your brain treats future-you like a stranger. Stop dumping today's work on them; read a quick message from them and solve 1 question right now.",
    ),
]

DEFAULT_ITEMS = [
    {
        "id": 1,
        "label": "Solve 1 question in 0-1 minute and get it right",
        "category": "Ugly Wins",
        "checked": False,
    },
    {
        "id": 2,
        "label": "Start right now without waiting for Monday (just 1 exercise)",
        "category": "Ugly Wins",
        "checked": False,
    },
    {
        "id": 3,
        "label": "Summarize 1 page in your own words without a highlighter",
        "category": "Ugly Wins",
        "checked": False,
    },
    {
        "id": 4,
        "label": "Explain a topic out loud to the wall",
        "category": "Focus & System",
        "checked": False,
    },
    {
        "id": 5,
        "label": "Leave the next exercise halfway done on purpose for tomorrow",
        "category": "Focus & System",
        "checked": False,
    },
    {
        "id": 6,
        "label": "Study in a dedicated spot instead of your bed",
        "category": "Focus & System",
        "checked": False,
    },
    {
        "id": 7,
        "label": "Cut today's study plan in half and actually finish it",
        "category": "Focus & System",
        "checked": False,
    },
]

FUTURE_MESSAGES = [
    "bro i know opening that book feels impossible right now, just solve 1 question and stop, the rest usually follows.",
    "texting you from 3 years ahead: put the yellow highlighter down. painting the page yellow doesn't put it in your brain.",
    "if you're lying in bed scrolling right now, get up. your bed is for sleeping, not pretending to study.",
    "you feel a little crazy talking to the wall, right? keep doing it, the stuff you explained to that wall literally saved us on the exam.",
    "not in the mood today? fine, just do one 0-1 minute question. call it a stupid win and take the tick, it beats zero.",
    "i lost count of how many times we said 'i'll start fresh tomorrow.' start messy today, that's enough.",
    "stop lying to yourself with an 8-hour plan at 1 a.m. study 1-2 real hours and go do whatever you want after.",
    "you missed yesterday, okay, don't burn the whole week over it. drop the 'what the hell' mindset and grab 1 tick.",
    "real talk: motivation shows up after you start, never before. give it 5 minutes first.",
    "put your phone in another room. the world won't end if you don't check it for 20 minutes, i tested it.",
    "just summarize 1 page in your own words today. way better than rereading the same paragraph ten times.",
    "don't stop at a clean ending. start the next problem, leave it halfway, and tomorrow starting will feel ten times easier.",
    "bored of your desk? move to the kitchen table, the balcony, or a library. same spot equals same lazy autopilot.",
    "that 15-minute session you think is pointless right now? it saved us weeks later, trust me.",
    "don't slam the book shut when you get a question wrong. if you don't learn it today, it's showing up on the test.",
    "i'm chilling right now because you didn't skip that one ugly win today. go get one more tick.",
    "doesn't matter what time it is, stop saying 'today is wasted.' even 2 questions before bed counts.",
    "grab your favorite drink, put on some instrumental music, and stop treating studying like a punishment.",
    "you're wasting 2 hours making a color-coded schedule. skip the stickers and just open the first topic.",
    "close that random video you're watching. in 3 years you won't remember the video, but you'll feel today's effort.",
    "it's really not that hard, only the first 3 minutes suck. get past those 3 minutes and you're rolling.",
    "broke your streak? who cares. solve 1 question right now and put the green check back up.",
    "your notes don't have to look aesthetic for social media. messy notes in your head beat pretty notes you never read.",
    "solve just one 60-second question and get it right. that tiny hit of progress carries the whole day.",
    "if you want to do future-you a favor, look at the material for 10 minutes today instead of dumping it on me.",
    "exhausted? do one 15-minute mini round. way better than doing literally nothing.",
    "stop comparing your pace to your friends. worry about filling your own win table.",
    "if you're telling yourself 'i'll start in a bit,' you know that bit never comes. open it now.",
    "didn't understand what you just read? close the book and explain it out loud like you're teaching a 10-year-old.",
    "just collect 3 stupid wins today, that's all. consistency beats destroying yourself once a month.",
    "don't write 'wake up at 6 a.m. and study 10 hours' tonight. we both know you're hitting snooze. keep it realistic.",
    "switching study spots wakes your brain up automatically. try it, it actually works.",
    "getting a question wrong doesn't mean you're dumb. that's literally why you're practicing.",
    "those 20 pages you're dreading actually take like half an hour. stop blowing it up in your head.",
    "tiny ticks stack up faster than you think. even 1 tick today puts you ahead of yesterday.",
    "if you reach for that yellow highlighter again i'm taking it away. write a 3-word note in the margin instead.",
    "feeling bored in the first 10 minutes is normal, your brain is just resisting. push through it.",
    "mind feeling scattered? spend 2 minutes clearing your desk, grab some water, then sit down.",
    "you can't finish everything in one day and you don't need to. just take today's piece.",
    "put in 1 solid hour today so you don't have to pull an energy-drink all-nighter before the exam.",
    "ignore that notification. whatever it is, it can wait 25 minutes.",
    "you're wishing you had started last week, right? don't say the exact same thing next week about today.",
    "if you want to actually learn a topic, quiz yourself first, then look at what you missed.",
    "understand 1 hard problem completely today. beats rushing through 10 easy ones on autopilot.",
    "from 3 years in the future: those evenings you refused to quit are the whole reason we made it.",
    "zero energy? open the notebook, write the title, read one line. if nothing clicks, you can stop.",
    "stop watching 8-hour study-with-me videos and feeling guilty. 1 focused hour of your own is enough.",
    "talking to a wall feels weird, sure, but silent reading lets your mind wander. speaking forces focus.",
    "just tick 2 ugly wins today. anything on top of that is a bonus.",
    "stop counting how much is left before you even start. just look at the single page in front of you.",
    "you can't study in bed, your eyes close in 5 minutes. move to a chair or the kitchen table.",
    "just because yesterday went great doesn't mean you should coast today. keep the rhythm alive.",
    "don't downplay that rush when you nail a question under 1 minute. that's literally what the table is for.",
    "head too noisy? sit quietly for 3 minutes with no screens, then start with the easiest task.",
    "nobody is born disciplined, everyone just tricks themselves into starting with tiny steps.",
    "if you're reading this and still haven't started, count 3-2-1 and open the first question. no thinking.",
    "half-finished plan is still infinitely better than a plan you never started.",
    "stop saying 'i hate studying' and find the fun part: that relief when something finally clicks.",
    "split 1 hour in half: 30 minutes on, 10 minutes off, 30 minutes on. super doable.",
    "turn it into a mini game: time yourself on 5 questions and try to beat your own pace.",
    "watching a lecture video doesn't count if you're zoned out. pause it and try solving one yourself.",
    "don't burn yourself out today, just don't end on zero. remember the 1-tick rule.",
    "future-you is counting on you right now, don't leave him hanging.",
    "sometimes the biggest win of the day is just not touching your phone for 30 minutes. go tick it off.",
    "don't be scared to revisit old topics, forgetting is normal. a 10-minute review brings it right back.",
    "the task you're avoiding isn't a monster, it only looks huge until you actually touch it.",
    "switch it up today and study in a totally random corner of the house for 20 minutes.",
    "you don't need a fancy error notebook, just re-try the questions you missed tomorrow.",
    "don't beat yourself up, you're not a machine. just don't hide behind excuses either.",
    "15 minutes right now means zero guilt when your head hits the pillow tonight.",
    "expecting 100% performance every single day is unrealistic. on bad days, drive in second gear.",
    "nobody else is walking into that exam room for you, so lay down one small brick today.",
    "random thought pops up while studying? jot it on scrap paper for later and get back to the page.",
    "when you finish a topic, read 2 lines of the next one before closing the book. tomorrow-you will thank you.",
    "zero motivation today? perfect, that means today is a pure discipline rep. solve 1 question.",
    "highlighting the whole textbook makes great modern art, terrible exam prep.",
    "caught yourself stumbling while explaining to the wall? good, you just found the exact gap to fix.",
    "seriously, sometimes solving just 1 question flips the entire trajectory of your week.",
    "don't say 'just 10 minutes on social media' before studying, that's a trap. put the reward after.",
    "'i'm just not in the mood' is a trap. if you wait for the mood, the whole month disappears.",
    "reward yourself, just earn the tick first. then watch whatever you want guilt-free.",
    "cut today's goal in half. write 2 hours instead of 4, and actually finish those 2 hours.",
    "don't peek at the answer key the second you get stuck. wrestle with it for 2 extra minutes first.",
    "today is one of those days you'll look back on and think 'thank god i didn't give up there.'",
    "fresh tea, clean desk, new page. and not in 10 minutes, right now.",
    "memorize just 10 terms today, say them out loud to the wall, done.",
    "don't throw away 10 days of work just because you missed 1 day. pick up right where you left off.",
    "stop checking how fast everyone else is moving. just make sure your direction is right.",
    "break the task into 5-minute chunks. only promise yourself the first 5 minutes.",
    "sometimes you don't hate the subject, your desk is just a mess and it's stressing you out.",
    "stop dragging it out past midnight. do 1 focused hour during the day and get actual sleep.",
    "even one silly win today leaves you better off than yesterday. don't forget that.",
    "read a page, flip the book face down, and write 3 things you remember on a blank sheet.",
    "super tired today? do one easy practice set and take the tick. keep the rhythm.",
    "everyone says 'i'll start tomorrow,' the people who win are the ones who do a tiny bit today.",
    "in a year today's stress will look funny, but the study habit you build right now stays.",
    "put your phone on silent face-down. it'll still be there in 20 minutes.",
    "explain a concept to a friend in 3 minutes, you'll realize how much better you understand it.",
    "truly understand 1 single page today instead of zombie-reading 20.",
    "feeling lazy is normal, i still get lazy too, it fades the second you take the first step.",
    "don't leave the ugly win table empty today. no matter how small, write it and tick it.",
    "don't scroll the second you wake up. wash your face, review something for 10 minutes first.",
    "every small review you do today cuts your future panic in half.",
    "brain overwhelmed? split the chapter into tiny subheadings and explain each one to the wall.",
    "every question you miss today is one less surprise on exam day.",
    "stop calling yourself lazy. you're not lazy, your starting friction is just too high. shrink the first step.",
    "set a 5-minute timer. if you want to quit when it rings, fine. usually you'll keep going.",
    "going to a library or a quiet cafe alone can boost your focus by 50%.",
    "do yourself a favor tonight: leave tomorrow's first question open on your desk before you sleep.",
    "plans are meant to bend. what matters is not quitting when they do.",
    "solve 1 question right now and you save today. solve 5 and you save the week.",
    "stop rewriting your old notes to look neat. jump straight into practice problems.",
    "nobody has it all together, everyone starts sloppy and fixes it along the way.",
    "spend just 15 minutes on your hardest subject today, then switch to one you like.",
    "keeping small promises to yourself builds real confidence. worth it for that alone.",
    "getting off the couch and sitting at the desk feels huge, but it literally takes 10 seconds.",
    "you can't give 100% every day. giving 20% on a rough day is still a win.",
    "you don't have to finish the whole chapter today. learn half, leave half for tomorrow.",
    "raise your voice a bit when explaining to the wall, wakes you right up.",
    "if you've kept your hands off your phone for 1 minute, that's already a start. keep going.",
    "stop panicking about the big final exam and just focus on getting today's tick.",
    "sometimes a 10-minute walk does more for your focus than staring at a page for an hour.",
    "don't know how many ticks you got today, just don't end on zero. get at least 1.",
    "future-you is sipping coffee right now thinking 'glad we pushed through that day.' don't mess it up.",
    "drink some water while studying, dehydration tanks your focus faster than you think.",
    "you don't have to prove anything to anyone today, just add 1 tick to your own table.",
    "take breaks when stuck, just don't spend the break doomscrolling. look out a window instead.",
    "when you get a question right, make sure you know why. if it was a lucky guess, check it.",
    "you don't need a Monday, the 1st of the month, or New Year's. today is a great day to start.",
    "head crowded? take 5 deep breaths, then focus on just one single line item.",
    "i'm literally you from the future, trust me: half an hour right now is worth gold later.",
    "add just 1 ugly win and tick it off, momentum handles the rest.",
    "worrying about whether you'll finish on time steals your time. stop worrying, solve 1 problem.",
    "keep only the book and pen you're using on the desk. clutter tires your eyes.",
    "left something unfinished today? don't feel guilty, it'll be way easier to jump back in tomorrow.",
    "alright get up, let's see that 0-1 minute question solved right.",
    "nobody sees the quiet hours you put in, but everybody will see the result.",
    "don't be mad at yourself today, just say 'let's try 10 minutes' and sit down.",
    "put the highlighters in a drawer. today it's just you and a regular pen.",
    "today's tiny step is the foundation for tomorrow's peace of mind. take it seriously, not tensely.",
    "bro we're so close, push through this stretch with the system and life gets way smoother.",
    "feeling bored means your brain is actually stretching to learn something new. good sign.",
    "do yourself a solid and start 20 minutes earlier today so your evening is completely free.",
    "don't panic when you forget stuff, repetition locks it in like concrete.",
    "last reminder: get out of bed, grab water, switch spots, get 1 tick. that simple.",
]

PLACEHOLDER_TEXT = "Write a small win (e.g. 15 min phone-free)..."


class StudyProgramApp:
    def __init__(self, root: tk.Tk) -> None:
        self.root = root
        self.root.title("Study Program")
        self.root.geometry("720x720")
        self.root.minsize(560, 560)
        self.root.configure(bg=BG_MAIN)

        self.data = self.load_data()
        self.ensure_today_message()

        self.active_tab = "wins"
        self.tab_buttons: dict[str, tk.Button] = {}
        self.tab_frames: dict[str, tk.Frame] = {}
        self.selected_category = "Ugly Wins"

        self.build_ui()
        self.switch_tab("wins")
        self.render_items()
        self.update_stats()

    def load_data(self) -> dict:
        if DATA_FILE.exists():
            try:
                with DATA_FILE.open("r", encoding="utf-8") as f:
                    loaded = json.load(f)
                if isinstance(loaded, dict) and "items" in loaded:
                    loaded.setdefault("total_ticks", 0)
                    loaded.setdefault("streak_days", 0)
                    loaded.setdefault("seen_message_indices", [])
                    loaded.setdefault("last_message_date", "")
                    loaded.setdefault("today_message_index", 0)
                    loaded.setdefault("today_user_reply", "")
                    return loaded
            except (json.JSONDecodeError, OSError):
                pass
        return {
            "total_ticks": 0,
            "streak_days": 0,
            "seen_message_indices": [],
            "last_message_date": "",
            "today_message_index": 0,
            "today_user_reply": "",
            "items": [dict(item) for item in DEFAULT_ITEMS],
        }

    def save_data(self) -> None:
        with DATA_FILE.open("w", encoding="utf-8") as f:
            json.dump(self.data, f, ensure_ascii=False, indent=2)

    def ensure_today_message(self) -> None:
        today_str = date.today().isoformat()
        if self.data.get("last_message_date") == today_str:
            idx = self.data.get("today_message_index", 0)
            if 0 <= idx < len(FUTURE_MESSAGES):
                return

        seen = [
            i
            for i in self.data.get("seen_message_indices", [])
            if 0 <= i < len(FUTURE_MESSAGES)
        ]
        available = [i for i in range(len(FUTURE_MESSAGES)) if i not in seen]

        if not available:
            seen = []
            available = list(range(len(FUTURE_MESSAGES)))

        chosen = random.choice(available)
        seen.append(chosen)

        self.data["seen_message_indices"] = seen
        self.data["last_message_date"] = today_str
        self.data["today_message_index"] = chosen
        self.data["today_user_reply"] = ""
        self.save_data()

    def build_ui(self) -> None:
        header = tk.Frame(self.root, bg=BG_HEADER, padx=24, pady=18)
        header.pack(fill="x")

        title_row = tk.Frame(header, bg=BG_HEADER)
        title_row.pack(fill="x")

        tk.Label(
            title_row,
            text="Study Program",
            font=(FONT_FAMILY, 17, "bold"),
            fg=TEXT_PRIMARY,
            bg=BG_HEADER,
        ).pack(side="left")

        badges_row = tk.Frame(header, bg=BG_HEADER)
        badges_row.pack(fill="x", pady=(10, 12))

        self.today_badge = self._make_badge(badges_row, "#1E293B", TEXT_PRIMARY)
        self.streak_badge = self._make_badge(badges_row, "#1E293B", "#FBBF24")
        self.total_badge = self._make_badge(badges_row, "#112921", TEXT_DONE)

        self.progress_canvas = tk.Canvas(
            header,
            height=8,
            bg="#1E293B",
            highlightthickness=0,
        )
        self.progress_canvas.pack(fill="x")
        self.progress_canvas.bind("<Configure>", lambda _e: self.draw_progress())

        nav_bar = tk.Frame(self.root, bg=BG_MAIN, padx=24, pady=12)
        nav_bar.pack(fill="x")

        pill_container = tk.Frame(nav_bar, bg=BG_HEADER, padx=4, pady=4)
        pill_container.pack(anchor="w")

        tabs = [
            ("wins", "Wins"),
            ("stops", "7-Stop System"),
            ("future", "Future Me"),
        ]
        for key, text in tabs:
            btn = tk.Button(
                pill_container,
                text=text,
                font=(FONT_FAMILY, 9, "bold"),
                relief="flat",
                bd=0,
                padx=14,
                pady=7,
                cursor="hand2",
                command=lambda k=key: self.switch_tab(k),
            )
            btn.pack(side="left", padx=2)
            self.tab_buttons[key] = btn

        self.content_area = tk.Frame(self.root, bg=BG_MAIN)
        self.content_area.pack(fill="both", expand=True, padx=24, pady=(0, 16))

        self.tab_frames["wins"] = tk.Frame(self.content_area, bg=BG_MAIN)
        self.tab_frames["stops"] = tk.Frame(self.content_area, bg=BG_MAIN)
        self.tab_frames["future"] = tk.Frame(self.content_area, bg=BG_MAIN)

        self.build_wins_tab(self.tab_frames["wins"])
        self.build_stops_tab(self.tab_frames["stops"])
        self.build_future_tab(self.tab_frames["future"])

    def _make_badge(self, parent: tk.Frame, bg: str, fg: str) -> tk.Label:
        lbl = tk.Label(
            parent,
            text="",
            font=(FONT_FAMILY, 9, "bold"),
            fg=fg,
            bg=bg,
            padx=10,
            pady=4,
        )
        lbl.pack(side="left", padx=(0, 8))
        return lbl

    def switch_tab(self, key: str) -> None:
        self.active_tab = key
        for tab_key, frame in self.tab_frames.items():
            frame.pack_forget()
            btn = self.tab_buttons[tab_key]
            if tab_key == key:
                btn.configure(bg=ACCENT_GREEN_DARK, fg="#FFFFFF", activebackground=ACCENT_GREEN_DARK)
            else:
                btn.configure(bg=BG_HEADER, fg=TEXT_MUTED, activebackground=BG_CARD)
        self.tab_frames[key].pack(fill="both", expand=True)

    def build_wins_tab(self, parent: tk.Frame) -> None:
        add_card = tk.Frame(
            parent,
            bg=BG_CARD,
            padx=10,
            pady=8,
            highlightbackground=BORDER_DEFAULT,
            highlightthickness=1,
        )
        add_card.pack(fill="x", pady=(0, 10))

        self.new_entry = tk.Entry(
            add_card,
            font=(FONT_FAMILY, 10),
            bg=BG_CARD,
            fg=TEXT_MUTED,
            insertbackground=TEXT_PRIMARY,
            relief="flat",
            bd=0,
        )
        self.new_entry.insert(0, PLACEHOLDER_TEXT)
        self.new_entry.pack(side="left", fill="x", expand=True, ipady=4, padx=(4, 8))
        self.new_entry.bind("<FocusIn>", self._clear_placeholder)
        self.new_entry.bind("<FocusOut>", self._restore_placeholder)
        self.new_entry.bind("<Return>", lambda _e: self.add_custom_win())

        self.cat_toggle_btn = tk.Button(
            add_card,
            text=self.selected_category,
            font=(FONT_FAMILY, 9),
            bg=BG_HEADER,
            fg=TEXT_SECONDARY,
            activebackground=BG_CARD_HOVER,
            activeforeground=TEXT_PRIMARY,
            relief="flat",
            padx=10,
            pady=5,
            cursor="hand2",
            command=self.toggle_category_choice,
        )
        self.cat_toggle_btn.pack(side="left", padx=(0, 8))

        tk.Button(
            add_card,
            text="+ Add",
            font=(FONT_FAMILY, 9, "bold"),
            bg=ACCENT_GREEN_DARK,
            fg="#FFFFFF",
            activebackground=ACCENT_GREEN,
            activeforeground="#FFFFFF",
            relief="flat",
            padx=14,
            pady=5,
            cursor="hand2",
            command=self.add_custom_win,
        ).pack(side="left")

        list_wrap = tk.Frame(parent, bg=BG_MAIN)
        list_wrap.pack(fill="both", expand=True)

        self.wins_canvas = tk.Canvas(list_wrap, bg=BG_MAIN, highlightthickness=0)
        scrollbar = tk.Scrollbar(list_wrap, orient="vertical", command=self.wins_canvas.yview)
        self.items_frame = tk.Frame(self.wins_canvas, bg=BG_MAIN)

        self.items_frame.bind(
            "<Configure>",
            lambda _e: self.wins_canvas.configure(scrollregion=self.wins_canvas.bbox("all")),
        )
        win_id = self.wins_canvas.create_window((0, 0), window=self.items_frame, anchor="nw")
        self.wins_canvas.bind(
            "<Configure>",
            lambda e: self.wins_canvas.itemconfigure(win_id, width=e.width),
        )
        self.wins_canvas.configure(yscrollcommand=scrollbar.set)
        self.wins_canvas.bind_all("<MouseWheel>", self._on_mousewheel)

        self.wins_canvas.pack(side="left", fill="both", expand=True)
        scrollbar.pack(side="right", fill="y")

        footer = tk.Frame(parent, bg=BG_MAIN, pady=8)
        footer.pack(fill="x")

        tk.Label(
            footer,
            text="Any stupid win is a win.",
            font=(FONT_FAMILY, 9),
            fg=TEXT_MUTED,
            bg=BG_MAIN,
        ).pack(side="left")

        tk.Button(
            footer,
            text="Finish Day (Reset Ticks)",
            font=(FONT_FAMILY, 9, "bold"),
            bg=BG_CARD,
            fg=TEXT_SECONDARY,
            activebackground=BG_CARD_HOVER,
            activeforeground=TEXT_PRIMARY,
            relief="flat",
            padx=14,
            pady=6,
            cursor="hand2",
            command=self.reset_day,
        ).pack(side="right")

    def toggle_category_choice(self) -> None:
        if self.selected_category == "Ugly Wins":
            self.selected_category = "Focus & System"
        else:
            self.selected_category = "Ugly Wins"
        self.cat_toggle_btn.configure(text=self.selected_category)

    def _on_mousewheel(self, event: tk.Event) -> None:
        if self.active_tab == "wins":
            self.wins_canvas.yview_scroll(int(-1 * (event.delta / 120)), "units")
        elif self.active_tab == "stops":
            self.stops_canvas.yview_scroll(int(-1 * (event.delta / 120)), "units")

    def _clear_placeholder(self, _event: tk.Event) -> None:
        if self.new_entry.get() == PLACEHOLDER_TEXT:
            self.new_entry.delete(0, tk.END)
            self.new_entry.configure(fg=TEXT_PRIMARY)

    def _restore_placeholder(self, _event: tk.Event) -> None:
        if not self.new_entry.get().strip():
            self.new_entry.insert(0, PLACEHOLDER_TEXT)
            self.new_entry.configure(fg=TEXT_MUTED)

    def build_stops_tab(self, parent: tk.Frame) -> None:
        self.stops_canvas = tk.Canvas(parent, bg=BG_MAIN, highlightthickness=0)
        scrollbar = tk.Scrollbar(parent, orient="vertical", command=self.stops_canvas.yview)
        container = tk.Frame(self.stops_canvas, bg=BG_MAIN)

        container.bind(
            "<Configure>",
            lambda _e: self.stops_canvas.configure(scrollregion=self.stops_canvas.bbox("all")),
        )
        win_id = self.stops_canvas.create_window((0, 0), window=container, anchor="nw")
        self.stops_canvas.bind(
            "<Configure>",
            lambda e: self.stops_canvas.itemconfigure(win_id, width=e.width),
        )
        self.stops_canvas.configure(yscrollcommand=scrollbar.set)
        self.stops_canvas.pack(side="left", fill="both", expand=True)
        scrollbar.pack(side="right", fill="y")

        for num, title, desc in VIDEO_STOPS:
            card = tk.Frame(
                container,
                bg=BG_CARD,
                padx=14,
                pady=12,
                highlightbackground=BORDER_DEFAULT,
                highlightthickness=1,
            )
            card.pack(fill="x", pady=5)

            badge = tk.Label(
                card,
                text=num,
                font=(FONT_FAMILY, 10, "bold"),
                fg="#FFFFFF",
                bg=ACCENT_GREEN_DARK,
                width=3,
                pady=3,
            )
            badge.pack(side="left", anchor="n", padx=(0, 12), pady=2)

            text_col = tk.Frame(card, bg=BG_CARD)
            text_col.pack(side="left", fill="x", expand=True)

            tk.Label(
                text_col,
                text=title,
                font=(FONT_FAMILY, 10, "bold"),
                fg=TEXT_PRIMARY,
                bg=BG_CARD,
                anchor="w",
                wraplength=540,
                justify="left",
            ).pack(fill="x")

            tk.Label(
                text_col,
                text=desc,
                font=(FONT_FAMILY, 9),
                fg=TEXT_MUTED,
                bg=BG_CARD,
                anchor="w",
                wraplength=540,
                justify="left",
            ).pack(fill="x", pady=(4, 0))

    def build_future_tab(self, parent: tk.Frame) -> None:
        chat_shell = tk.Frame(
            parent,
            bg=BG_CARD,
            highlightbackground=BORDER_DEFAULT,
            highlightthickness=1,
        )
        chat_shell.pack(fill="both", expand=True)

        top_bar = tk.Frame(chat_shell, bg=BG_HEADER, padx=16, pady=12)
        top_bar.pack(fill="x")

        avatar = tk.Label(
            top_bar,
            text="3Y",
            font=(FONT_FAMILY, 10, "bold"),
            fg="#FFFFFF",
            bg=ACCENT_GREEN_DARK,
            width=4,
            pady=6,
        )
        avatar.pack(side="left", padx=(0, 12))

        info_col = tk.Frame(top_bar, bg=BG_HEADER)
        info_col.pack(side="left", fill="x", expand=True)

        tk.Label(
            info_col,
            text="Future Me (3 Years Ahead)",
            font=(FONT_FAMILY, 11, "bold"),
            fg=TEXT_PRIMARY,
            bg=BG_HEADER,
            anchor="w",
        ).pack(fill="x")

        seen_count = len(self.data.get("seen_message_indices", []))
        total_msgs = len(FUTURE_MESSAGES)
        tk.Label(
            info_col,
            text=f"online  -  today's message ({seen_count}/{total_msgs} seen, no repeats)",
            font=(FONT_FAMILY, 8),
            fg=TEXT_DONE,
            bg=BG_HEADER,
            anchor="w",
        ).pack(fill="x")

        self.chat_body = tk.Frame(chat_shell, bg=BG_MAIN, padx=18, pady=18)
        self.chat_body.pack(fill="both", expand=True)

        tk.Label(
            self.chat_body,
            text=f"TODAY  -  {self.data['last_message_date']}",
            font=(FONT_FAMILY, 8, "bold"),
            fg=TEXT_MUTED,
            bg=BG_MAIN,
        ).pack(pady=(0, 14))

        msg_idx = self.data.get("today_message_index", 0)
        msg_text = FUTURE_MESSAGES[msg_idx]

        incoming_wrap = tk.Frame(self.chat_body, bg=BG_MAIN)
        incoming_wrap.pack(fill="x", anchor="w", pady=(0, 12))

        incoming_bubble = tk.Frame(
            incoming_wrap,
            bg=BG_CARD,
            padx=14,
            pady=12,
            highlightbackground=BORDER_DEFAULT,
            highlightthickness=1,
        )
        incoming_bubble.pack(anchor="w")

        tk.Label(
            incoming_bubble,
            text=msg_text,
            font=(FONT_FAMILY, 10),
            fg=TEXT_PRIMARY,
            bg=BG_CARD,
            wraplength=460,
            justify="left",
        ).pack(anchor="w")

        tk.Label(
            incoming_bubble,
            text="sent from 3 years ahead",
            font=(FONT_FAMILY, 8),
            fg=TEXT_MUTED,
            bg=BG_CARD,
        ).pack(anchor="e", pady=(6, 0))

        self.reply_container = tk.Frame(self.chat_body, bg=BG_MAIN)
        self.reply_container.pack(fill="x", anchor="e", pady=(4, 0))
        self._render_user_reply()

        input_bar = tk.Frame(chat_shell, bg=BG_HEADER, padx=12, pady=10)
        input_bar.pack(fill="x", side="bottom")

        self.reply_entry = tk.Entry(
            input_bar,
            font=(FONT_FAMILY, 10),
            bg=BG_CARD,
            fg=TEXT_PRIMARY,
            insertbackground=TEXT_PRIMARY,
            relief="flat",
            bd=0,
        )
        self.reply_entry.pack(side="left", fill="x", expand=True, ipady=7, padx=(4, 8))
        self.reply_entry.bind("<Return>", lambda _e: self.send_reply_to_future())

        tk.Button(
            input_bar,
            text="Send",
            font=(FONT_FAMILY, 9, "bold"),
            bg=ACCENT_GREEN_DARK,
            fg="#FFFFFF",
            activebackground=ACCENT_GREEN,
            activeforeground="#FFFFFF",
            relief="flat",
            padx=16,
            pady=6,
            cursor="hand2",
            command=self.send_reply_to_future,
        ).pack(side="right")

    def _render_user_reply(self) -> None:
        for widget in self.reply_container.winfo_children():
            widget.destroy()

        reply_text = self.data.get("today_user_reply", "").strip()
        if not reply_text:
            return

        bubble = tk.Frame(
            self.reply_container,
            bg=BG_CARD_DONE,
            padx=14,
            pady=10,
            highlightbackground=BORDER_DONE,
            highlightthickness=1,
        )
        bubble.pack(anchor="e")

        tk.Label(
            bubble,
            text=reply_text,
            font=(FONT_FAMILY, 10),
            fg=TEXT_PRIMARY,
            bg=BG_CARD_DONE,
            wraplength=440,
            justify="left",
        ).pack(anchor="w")

        tk.Label(
            bubble,
            text="You (sent)",
            font=(FONT_FAMILY, 8),
            fg=TEXT_DONE,
            bg=BG_CARD_DONE,
        ).pack(anchor="e", pady=(4, 0))

    def send_reply_to_future(self) -> None:
        text = self.reply_entry.get().strip()
        if not text:
            return
        self.data["today_user_reply"] = text
        self.reply_entry.delete(0, tk.END)
        self.save_data()
        self._render_user_reply()

    def render_items(self) -> None:
        for widget in self.items_frame.winfo_children():
            widget.destroy()

        categories = ["Ugly Wins", "Focus & System"]
        for category in categories:
            cat_items = [item for item in self.data["items"] if item["category"] == category]
            if not cat_items:
                continue

            tk.Label(
                self.items_frame,
                text=category.upper(),
                font=(FONT_FAMILY, 8, "bold"),
                fg=TEXT_MUTED,
                bg=BG_MAIN,
                anchor="w",
            ).pack(fill="x", pady=(10, 5))

            for item in cat_items:
                self._create_win_card(item)

    def _create_win_card(self, item: dict) -> None:
        checked = item["checked"]
        card_bg = BG_CARD_DONE if checked else BG_CARD
        border_col = BORDER_DONE if checked else BORDER_DEFAULT
        text_col = TEXT_DONE if checked else TEXT_PRIMARY
        lbl_font = (FONT_FAMILY, 10, "overstrike") if checked else (FONT_FAMILY, 10)

        card = tk.Frame(
            self.items_frame,
            bg=card_bg,
            padx=12,
            pady=10,
            highlightbackground=border_col,
            highlightthickness=1,
            cursor="hand2",
        )
        card.pack(fill="x", pady=4)

        circle = tk.Canvas(
            card,
            width=24,
            height=24,
            bg=card_bg,
            highlightthickness=0,
            cursor="hand2",
        )
        circle.pack(side="left", padx=(0, 12))

        if checked:
            circle.create_oval(2, 2, 22, 22, fill=ACCENT_GREEN, outline=ACCENT_GREEN)
            circle.create_line(
                7, 12, 11, 16, 17, 8, fill="#FFFFFF", width=2, capstyle="round", joinstyle="round"
            )
        else:
            circle.create_oval(2, 2, 22, 22, fill=card_bg, outline="#64748B", width=2)

        label = tk.Label(
            card,
            text=item["label"],
            font=lbl_font,
            fg=text_col,
            bg=card_bg,
            anchor="w",
            wraplength=500,
            justify="left",
            cursor="hand2",
        )
        label.pack(side="left", fill="x", expand=True)

        del_btn = tk.Button(
            card,
            text="X",
            font=(FONT_FAMILY, 9, "bold"),
            bg=card_bg,
            fg=TEXT_MUTED,
            activebackground=card_bg,
            activeforeground=DANGER,
            relief="flat",
            bd=0,
            padx=6,
            cursor="hand2",
            command=lambda item_id=item["id"]: self.delete_item(item_id),
        )
        del_btn.pack(side="right", padx=(8, 0))

        for widget in (card, circle, label):
            widget.bind("<Button-1>", lambda _e, item_id=item["id"]: self.toggle_item(item_id))
            if not checked:
                widget.bind(
                    "<Enter>",
                    lambda _e, c=card, cir=circle, lbl=label, btn=del_btn: self._set_card_bg(
                        c, cir, lbl, btn, BG_CARD_HOVER
                    ),
                )
                widget.bind(
                    "<Leave>",
                    lambda _e, c=card, cir=circle, lbl=label, btn=del_btn: self._set_card_bg(
                        c, cir, lbl, btn, BG_CARD
                    ),
                )

    def _set_card_bg(
        self,
        card: tk.Frame,
        circle: tk.Canvas,
        label: tk.Label,
        btn: tk.Button,
        color: str,
    ) -> None:
        card.configure(bg=color)
        circle.configure(bg=color)
        label.configure(bg=color)
        btn.configure(bg=color)

    def toggle_item(self, item_id: int) -> None:
        for item in self.data["items"]:
            if item["id"] == item_id:
                new_state = not item["checked"]
                if new_state:
                    self.data["total_ticks"] += 1
                item["checked"] = new_state
                break
        self.save_data()
        self.render_items()
        self.update_stats()

    def add_custom_win(self) -> None:
        text = self.new_entry.get().strip()
        if not text or text == PLACEHOLDER_TEXT:
            return
        next_id = max((item["id"] for item in self.data["items"]), default=0) + 1
        self.data["items"].append(
            {
                "id": next_id,
                "label": text,
                "category": self.selected_category,
                "checked": False,
            }
        )
        self.new_entry.delete(0, tk.END)
        self.save_data()
        self.render_items()
        self.update_stats()

    def delete_item(self, item_id: int) -> None:
        self.data["items"] = [item for item in self.data["items"] if item["id"] != item_id]
        self.save_data()
        self.render_items()
        self.update_stats()

    def reset_day(self) -> None:
        if not self.data["items"]:
            return
        done_today = sum(1 for item in self.data["items"] if item["checked"])
        if messagebox.askyesno(
            "Finish Day",
            "Reset today's ticks? If you got at least 1 tick, your daily streak increases by +1.",
        ):
            if done_today > 0:
                self.data["streak_days"] += 1
            for item in self.data["items"]:
                item["checked"] = False
            self.save_data()
            self.render_items()
            self.update_stats()

    def draw_progress(self) -> None:
        self.progress_canvas.delete("all")
        width = self.progress_canvas.winfo_width()
        total = len(self.data["items"])
        done = sum(1 for item in self.data["items"] if item["checked"])
        ratio = (done / total) if total > 0 else 0
        fill_width = int(width * ratio)
        if fill_width > 0:
            self.progress_canvas.create_rectangle(
                0, 0, fill_width, 8, fill=ACCENT_GREEN, outline=""
            )

    def update_stats(self) -> None:
        total = len(self.data["items"])
        done = sum(1 for item in self.data["items"] if item["checked"])
        self.today_badge.config(text=f"Today: {done}/{total}")
        self.streak_badge.config(text=f"Streak: {self.data['streak_days']} days")
        self.total_badge.config(text=f"Total Green Ticks: {self.data['total_ticks']}")
        self.draw_progress()


def main() -> None:
    try:
        root = tk.Tk()
        StudyProgramApp(root)
        root.mainloop()
    except Exception:
        err = traceback.format_exc()
        try:
            ERROR_LOG.write_text(err, encoding="utf-8")
        except OSError:
            pass
        try:
            messagebox.showerror("Startup Error", err)
        except Exception:
            pass


if __name__ == "__main__":
    main()
  hope u enjoy it

if __name__ == "__main__":
    main()

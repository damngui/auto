-- AllInOneWordSuggestor_Full.lua
-- LocalScript -> StarterPlayerScripts
-- Versão "com todas as letras": dicionário que cobre A..Z e muitos prefixos (incluindo prefixes incomuns como "ox", "xyl").
-- Cria GUI compacta com botão flutuante para abrir/fechar, campo de entrada, teclado virtual e lista de sugestões.
-- Busca: starts-with (rápido por índice), fuzzy (Levenshtein) opcional e contains fallback.
-- Use somente em lugares que você tem permissão para modificar/automatizar.
-- Coloque em StarterPlayerScripts como LocalScript e rode Play Solo no Studio.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

math.randomseed(tick() + (player.UserId or 0))

-- ========== CONFIG ==========
local Config = {
	GUIWidth = 360,
	GUIHeight = 320,
	MaxSuggestions = 40,
	MaxIndexPrefix = 12,
	EnableFuzzyByDefault = true,
	FuzzyMaxDistance = 2,
	KeyboardKeyDelay = 0.02,
	UseServerAiRemoteIfPresent = true,
	ToggleGuiKey = Enum.KeyCode.P,
	BuildIndexYieldStep = 600,
	MiniButtonSize = UDim2.new(0,44,0,44),
	MiniButtonPos = UDim2.new(0,12,0,72),
}

-- ========== WORD LIST (ampla, cobrindo A..Z e prefixes raros) ==========
-- Esta lista foi curada para cobrir muitas iniciais e prefixes. Pode ser expandida substituindo por um ModuleScript LargeWordList em ReplicatedStorage.
local WORDS_RAW = {
	-- A
	"ability","able","about","above","absent","absolute","abstract","academic","accept","access","accident","account","accurate","acid","across",
	"action","active","actor","actual","adapt","address","adjust","admit","adult","advance","advice","advocate","aerial","affair","affect","afford",
	"afraid","agency","agenda","agent","aggregate","agile","agony","agree","ahead","aim","air","airport","aisle","alarm","album","alert","alien",
	"align","alike","alive","alloy","allow","almost","alone","alpha","already","alter","always","amaze","amber","ambition","amount","anchor","angle",
	"animal","announce","annual","answer","antique","anxiety","anyone","apart","apology","appear","apple","apply","appoint","approach","approve",
	"april","arch","area","arena","argue","arise","armor","arrange","arrival","arrive","arrow","article","artist","aspect","assist","assume",
	"assure","attach","attack","attempt","attend","attic","attitude","attract","auction","audio","august","aunt","author","auto","available","average",
	"avoid","award","aware","awesome","awkward","axis",
	-- B
	"baby","bacon","badge","balance","ball","banana","band","bank","banner","bar","barrel","basic","basis","basket","batch","bath","battery","battle",
	"beacon","beach","beam","bean","bear","beauty","become","bedroom","begin","behave","behind","believe","bell","belong","bench","benefit","best","better",
	"between","beyond","bicycle","bid","big","bike","binary","bind","biography","biology","bird","birth","bitter","black","blade","blank","blast","blend",
	"bless","blind","block","blood","bloom","blossom","blue","board","boat","body","bold","bolt","bond","bonus","book","boom","boost","boot","border",
	"borrow","boss","bother","bottle","bottom","bounce","boundary","bounty","box","brain","branch","brand","brave","bread","break","breathe","breed","brick",
	"bridge","brief","bright","bring","broad","broken","bronze","brook","brush","bubble","bucket","buddy","budget","build","bulk","bullet","bump","bundle",
	"burden","burn","burst","bus","bush","business","busy","butter","button","buyer","buzz",
	-- C
	"cabin","cable","cactus","cafe","cage","cake","calculate","calendar","call","calm","camera","camp","canal","cancel","candy","canvas","cap","capable",
	"capital","captain","capture","carbon","card","care","career","cargo","carpet","carry","cart","case","cash","castle","casual","catch","category","cattle",
	"cause","cave","cease","celebrate","cell","center","central","century","ceramic","cereal","certain","chain","chair","challenge","champion","change",
	"channel","chaos","chapter","charge","charity","chart","chase","cheap","check","cheek","cheese","chef","chemical","chest","chief","child","chilly",
	"choice","choose","chorus","chronic","chunk","church","circle","citizen","city","civil","claim","class","clean","clear","clerk","click","client","cliff",
	"climate","climb","clinic","clip","clock","close","cloth","cloud","club","coach","coal","coast","coat","code","coffee","coin","cold","collar","collect",
	"college","color","column","combine","comfort","comic","command","comment","common","company","compare","compass","compete","compile","complete","complex",
	"compose","concept","concern","concert","condition","confirm","conflict","connect","consent","console","constant","consume","contact","contain","content",
	"contest","context","control","convert","convince","cook","cool","copper","copy","corner","correct","cost","cotton","couch","could","council","count",
	"country","couple","courage","course","court","cousin","cover","cowboy","craft","crane","crash","create","credit","crew","cricket","crime","crisp","critic",
	"crown","cruise","crush","crystal","cube","culture","cup","cure","curious","current","curve","custom","cute","cycle",
	-- D
	"daily","damage","dance","danger","daring","dark","dash","data","date","deal","debate","debt","decade","decide","deck","declare","decorate","decrease",
	"dedicate","deep","defeat","defend","define","degree","delay","deliver","demand","demise","demo","dense","deny","depend","deposit","depth","derive",
	"describe","desert","design","desk","detail","detect","device","devil","diagram","dial","diamond","diary","dice","die","diet","differ","digital","dignity",
	"dilate","dinner","direct","dirt","dirty","disaster","discover","discuss","disease","dish","dismiss","display","distance","distinct","dive","divine","divide",
	"doctor","document","dodge","doll","dollar","domain","donate","donut","door","double","doubt","download","dozen","draft","drama","draw","dream","dress",
	"drift","drill","drink","drive","drop","drum","dry","duck","dual","duration","dust","duty","dynamic",
	-- E
	"eager","early","earn","earth","ease","easy","echo","edge","edit","educate","effect","effort","egg","eight","either","elder","elect","element","elite",
	"email","embark","embrace","emerge","emotion","empathy","employ","empty","enable","enact","end","enemy","energy","engine","enhance","enjoy","enlist",
	"enough","enter","entire","entry","envy","equal","equip","erase","error","escape","essay","estate","estimate","ethic","even","event","evidence","evil",
	"evolve","exact","exam","example","exceed","except","exchange","excite","exclude","excuse","execute","exercise","exhibit","exist","exit","expand","expect",
	"expense","expert","expire","explain","explode","explore","export","express","extend","external","extra","extreme","eye","eyebrow",
	-- F
	"fabric","face","facility","fact","factor","fade","fail","fair","faith","fake","fall","familiar","family","famous","fancy","fantasy","farm","fashion",
	"fast","fatal","father","fault","favor","feature","federal","feed","feel","female","fence","festival","fetch","fever","fiber","fiction","field","fierce",
	"fight","figure","file","fill","film","filter","final","finance","find","fine","finger","finish","fire","firm","first","fleet","flesh","flex","flight",
	"float","flock","flood","floor","flour","flower","fluid","flush","focus","fold","folk","follow","food","fool","foot","force","forest","forget","fork",
	"formal","format","former","fortune","forum","forward","found","frame","free","freeze","fresh","friend","fringe","front","fruit","fuel","full","fun",
	"function","fund","funny","future",
	-- G
	"gain","gala","gallery","game","gambit","gap","garage","garden","garlic","garnet","gasp","gate","gather","gauge","gaze","gear","gender","gene","general",
	"gentle","genuine","gesture","ghost","giant","gift","giggle","glance","glass","glide","global","glory","glove","glow","gold","good","goose","gospel",
	"gossip","govern","grace","grade","grain","grand","grant","grape","graph","grass","gravity","gray","great","green","greet","grief","grind","grip","grocery",
	"ground","group","grow","growth","guard","guess","guest","guide","guilt","guitar","gun","gush",
	-- H
	"habit","hail","hair","half","hall","halo","ham","hammer","hand","handle","hang","happen","happy","harbor","hard","harmony","harvest","hat","hate",
	"have","hawk","hazard","head","heal","health","hear","heart","heavy","height","hello","helmet","help","herald","hero","hidden","hide","high","hill",
	"hint","hire","history","hobby","hold","hole","holiday","hollow","home","honest","honey","hope","horizon","horn","horror","horse","hospital","host",
	"hotel","hour","house","hover","huge","human","humble","humor","hundred","hunger","hunt","hurry","hurt","husband","hybrid","hygiene",
	-- I
	"icon","idea","ideal","identify","idle","ignite","ignore","ill","image","imitate","impact","implement","impulse","inch","include","income","increase",
	"index","indicate","indoor","industry","infant","infect","infinite","influence","inform","inhale","inject","injury","ink","inner","input","inquire",
	"insane","insert","inside","inspect","inspire","install","instance","instant","instead","institute","instruct","integrate","intense","interest","internal",
	"international","internet","interval","interview","introduce","invest","invite","iron","island","isolate","issue","item","itself",
	-- J
	"jacket","jail","jam","jar","jazz","jealous","jeans","jelly","jewel","join","joint","joke","journal","journey","joy","judge","juice","jumper","jump",
	"junction","jungle","junior","jury","justice","just","juvenile",
	-- K
	"kale","keen","keep","kernel","key","kick","kid","kill","kind","king","kiss","kite","kitchen","knee","kneel","knife","knit","knock","know","kudos",
	-- L
	"label","labor","lace","lack","ladder","lady","lake","land","language","large","laser","last","late","later","laugh","lawn","layer","lazy","lead","leaf",
	"learn","lease","leather","leave","lecture","left","legal","legend","lend","length","less","lesson","letter","level","lever","liable","liberty","library",
	"license","life","lift","light","like","limit","line","link","lion","list","listen","literal","little","live","livery","load","loan","local","lock","logic",
	"lonely","long","look","loop","loose","lord","lose","loss","loud","love","lower","loyal","lucky","luggage","lumber","lunch","luxury",
	-- M
	"machine","magic","magnet","maid","mail","main","maintain","major","make","male","mall","man","manage","manner","manual","map","march","marine","market",
	"marvel","mask","mass","master","match","material","math","matrix","matter","maximum","maybe","maze","meal","mean","measure","mechanic","media","meet",
	"mellow","melt","member","memory","mental","menu","merchant","merit","merge","method","metric","middle","midnight","might","mile","milk","mill","mind",
	"mine","mini","minimum","minute","mirror","mix","mobile","model","modern","modify","module","moment","money","monitor","month","mood","moon","moral",
	"more","morning","mostly","mother","motion","motivate","motor","mount","mouse","move","movie","much","mud","museum","music","must","mutual","myth",
	-- N
	"nail","name","narrow","nation","native","natural","navy","near","neat","necessary","neck","need","negative","neighbor","nerve","network","neutral",
	"never","new","news","next","nice","night","noble","noise","nomad","normal","north","nose","note","notice","novel","number","nurse","nut","nylon",
	-- O (inclui "ox" prefixes)
	"oak","oasis","object","oblige","observe","obtain","occasion","occupy","ocean","octagon","october","offer","office","often","oil","okay","old","olive",
	"olympic","omen","omit","once","one","online","only","open","operate","opinion","oppose","option","orange","orbit","order","organ","origin","ornament",
	"other","ought","ounce","our","out","outer","outline","output","oval","oven","over","own","owner","oxygen","ox","oxbow","oxford","oxfordian","oxfordshire",
	"oxtail",
	-- P
	"pace","pack","package","page","paid","pain","paint","pair","pale","panel","panic","paper","parcel","parent","park","party","pass","patch","path","patient",
	"pattern","pause","payment","peace","peak","pearl","peer","pen","pencil","people","pepper","perfect","permit","person","phase","phone","photo","phrase",
	"physical","piano","pick","picture","piece","pilot","pin","pipe","pistol","pitch","place","plain","plan","planet","plant","plate","play","please","plot",
	"plug","plus","pocket","poem","poet","point","pole","police","policy","pond","pool","poor","popular","port","portion","position","positive","possess",
	"post","pot","potion","pouch","power","practice","praise","pray","precise","predict","prefer","prepare","present","press","pretty","price","pride","prime",
	"print","prior","prison","private","prize","probe","problem","process","produce","product","profit","project","promise","promote","proper","protect",
	"proud","prove","provide","public","pudding","pull","pulse","punch","pupil","purchase","pure","purpose","puzzle",
	-- Q
	"quack","quad","quail","quake","quality","quantum","quarter","quartz","queen","queer","query","quest","queue","quick","quiet","quilt","quit","quiz","quota",
	"quote","quorum","quench","quibble","quince","quiver","quirk",
	-- R
	"rabbit","race","rack","radar","radio","radius","rage","rail","rain","raise","rally","random","range","rank","rapid","rare","rate","rather","raven","raw",
	"reach","react","read","ready","real","reason","rebel","reboot","recall","receive","recipe","record","recover","redeem","reduce","refer","refine","reflect",
	"reform","refuse","regional","register","regret","regular","reign","reject","relax","release","relief","remain","remind","remove","render","renew","rent",
	"repair","repeat","replace","report","request","require","rescue","research","reserve","reside","resist","resolve","resort","resource","respect","rest",
	"result","retire","return","reveal","review","reward","rhythm","ribbon","rice","rich","ride","ridge","right","rigid","ring","rip","rise","risk","rival",
	"river","road","roam","roar","robot","rock","role","roll","roof","room","root","rope","rose","rough","round","route","royal","rubber","rude","ruin","rule",
	"run","rural","rush","rust",
	-- S
	"saber","sack","safari","safe","sail","salad","salary","sale","salt","sample","sand","satisfy","save","scale","scan","scar","scene","school","science","score",
	"screen","script","search","season","seat","second","secret","section","sector","secure","see","seek","select","self","sell","seminar","sense","sentence","series",
	"serve","service","session","set","settle","setup","severe","shade","shadow","shake","shall","shallow","shape","share","sharp","shave","sheep","sheet","shelf",
	"shell","shelter","shield","shift","shine","ship","shirt","shock","shoe","shoot","shop","short","should","shout","show","shrimp","shrug","shy","sibling","sick",
	"side","sight","sign","silent","silk","silver","simple","since","sing","singer","single","sink","sister","site","size","skill","skin","skirt","skull","sky",
	"sleep","slice","slide","slight","slim","slip","slow","small","smart","smile","smoke","smooth","snap","snow","soak","soap","social","soft","solar","soldier",
	"solid","solve","some","song","soon","sort","soul","sound","soup","source","south","space","spare","speak","special","speed","spell","spend","sphere","spice",
	"spider","spill","spin","spirit","split","spoil","spoken","sport","spot","spray","spread","spring","square","stable","stage","stain","stamp","stand","star",
	"start","state","static","station","stay","steal","steam","steel","steep","step","stick","still","sting","stock","stone","store","storm","story","stove",
	"strategy","stream","street","stress","strike","string","strong","structure","studio","study","stuff","stunt","style","subject","submit","subtle","sugar",
	"suggest","suit","summer","sun","super","supply","support","sure","surface","surge","surprise","survive","sustain","sweat","sweet","swift","swing","switch",
	"symbol","system",
	-- T
	"table","tactic","tail","take","tale","talent","talk","tank","target","task","taste","tax","team","teach","tech","teen","temper","temple","tend","term",
	"terrain","terror","test","text","thank","theft","theme","theory","there","thesis","thin","thing","think","third","thrive","throw","ticket","tide",
	"time","tiny","tip","tire","title","toast","today","token","tone","tongue","tool","tooth","topic","torch","total","touch","tough","tour","toward","tower",
	"trace","track","trade","trail","train","transfer","trap","trash","travel","treat","tree","trend","trial","tribe","trick","trim","trip","trophy","truck",
	"true","trust","truth","tube","tune","turbo","turn","turtle","twelve","twenty","type","typical",
	-- U
	"ultimate","umbrella","unable","uncle","under","undo","unify","unique","unit","unite","united","unless","unlike","unlock","until","unusual","update",
	"upgrade","uphold","upon","upper","urban","urge","urgent","usage","use","useful","user","usual","utility","utopia","utter",
	-- V
	"vacant","vacuum","vague","valet","valid","valley","value","van","vapor","variant","vary","vast","vault","vector","vehicle","velvet","vendor","venture",
	"venue","verge","verify","verse","version","vertical","very","vessel","veteran","vibrate","vicious","victim","victory","video","view","village","violin",
	"virtual","vision","visit","vital","vivid","vocal","voice","void","volume","voyage","vulnerable",
	-- W
	"wage","wait","wake","walk","wall","wander","want","war","warm","warn","wash","waste","watch","water","wave","way","weak","wealth","weapon","wear",
	"weave","wedding","weed","week","weight","welcome","well","west","wet","what","wheel","when","where","whisper","white","whole","whom","wide","width",
	"wife","wild","will","win","wind","window","wine","wing","winner","winter","wire","wise","wish","withdraw","within","without","wolf","woman","wonder",
	"wood","word","work","world","worry","worth","wrap","wreck","wrist","write","wrong",
	-- X (prefixes raros incluídos)
	"xray","xenon","xenial","xerox","xiphoid","xiphos","xiphodon","xylem","xylophone","xylitol","xylan","xylocarp","xylotomy","xyst",
	-- Y
	"yard","yarn","yawn","year","yearn","yeast","yell","yellow","yemen","yep","yes","yield","yogurt","yoke","young","youth","yummy","yurt",
	-- Z
	"zebra","zenith","zest","zinc","zip","zipper","zone","zoology","zoom","zucchini","zephyr"
}

-- ========== INDEXAÇÃO POR PREFIXO (ASSÍNCRONA PARA NÃO TRAVAR) ==========
local PREFIX_INDEX = {}
local indexed = false
spawn(function()
	local maxPref = math.max(1, math.min(Config.MaxIndexPrefix, 20))
	local step = Config.BuildIndexYieldStep or 500
	local cnt = 0
	for i = 1, #WORDS_RAW do
		local w = WORDS_RAW[i]
		if type(w) == "string" then
			local lw = w:lower()
			for p = 1, math.min(#lw, maxPref) do
				local pref = lw:sub(1,p)
				if not PREFIX_INDEX[pref] then PREFIX_INDEX[pref] = {} end
				table.insert(PREFIX_INDEX[pref], lw)
			end
		end
		cnt = cnt + 1
		if cnt >= step then
			cnt = 0
			RunService.Heartbeat:Wait()
		end
	end
	indexed = true
	print("[AllInOneWordSuggestor_Full] Índice construído. Prefixos indexados até", tostring(maxPref), "chars.")
end)

-- ========== LEVENSHTEIN (FUZZY) ==========
local function levenshtein(a, b)
	if a == b then return 0 end
	local la, lb = #a, #b
	if la == 0 then return lb end
	if lb == 0 then return la end
	local prev = {}
	for j = 0, lb do prev[j] = j end
	for i = 1, la do
		local cur = {}
		cur[0] = i
		local ai = a:sub(i,i)
		for j = 1, lb do
			local cost = (ai == b:sub(j,j)) and 0 or 1
			local deletion = prev[j] + 1
			local insertion = cur[j-1] + 1
			local substitution = prev[j-1] + cost
			local v = deletion
			if insertion < v then v = insertion end
			if substitution < v then v = substitution end
			cur[j] = v
		end
		prev = cur
	end
	return prev[lb]
end

-- ========== SUGESTÕES (starts-with, fuzzy, contains) ==========
local function getSuggestions(prefix, limit, fuzzyEnab

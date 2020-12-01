DROP THE DUST<br/>
//© A.A.CheckMaRev assminog@gmail.com tubmulur@yandex.ru 2020<br/>
//strNDigit Level 0 //[Vv]Event Global<br/>
CLASSES:<br/>
1.HIC 		//Главные параметры и функции смистемы HiFiIntelligentClub<br/>
2.CMD 		//Работа с входящей коммандой<br/>
3.GENRE 	//Работа со стилями и жанрами<br/>
4.PHRASE 	//Работа с фразой<br/>
5.CONNECTION 	//Работа с соединением<br/>
6.MANY 		//Работа с множеством<br/>
7.О2О 		//Работа с О2О<br/>
8.FLOAT 	//Работа с плавающей запятой<br/>
9.DIGIT 	//Цифровой экран<br/>
10.ALLINPUT 	//(Все входящие данные)<br/>
11.URL 		//Строка браузера URL<br/>
12.RCE 		//Функции Благословенного RCE.Framework<br/>

ALLINPUT /*!*/function strSafeUsers($_strRequest)<br/>
CONNECTION function фCreateListen_lnSock($_сСтр)<br/>
CMD function сКлючь()<br/>
CMD function сЗаменаСлэшУЕ($_сВход)<br/>
CMD function мУрлРазобратьПоток($_сСтр) 	//Разобрать стрим. Сергею Корякину и его коллеге в Ролексе Вадим Раскумандрину<br/>
CMD function arrEventLink($_arrParams, $_strGroove, $_strGrooveData='', $_bIzClearName=false, $strPage=0)<br/>
CMD function strQuery($_strEvent, $_strRequest)<br/>
CMD function arrGetEventSetter()<br/>
CMD function arrEventParams2Array($_strQuery)<br/>
CMD function arrRestrictAndReportActionAndParametrs($_arrIncome, $_strReplaceName='', $_strReplaceValue='')<br/>
CMD function arrPrepare($_strQuery, $_arrDataTypes=array())<br/>
CMD function arrPrepare2($_strQuery, $_arrDataTypes=array())<br/>
CMD function strArrayRec2JS($_arrParams, $_strLayerName='', $bIzFormat=false, $strFormatLR='')<br/>
CMD function strArray2JS($_arrParams, $_strArrName='')<br/>
DIGIT function strNDigit($_intN, $_str, $strPos="fromBegin", $_strNULLSymbol='_') //suffix/prefix<br/>
DIGIT function strNDigitVisible($_intN, $_str, $_strShowFrom='fromEnd')  //fromEnd/FromBegin<br/>
DIGIT function strNDigitMainTrace($_float)<br/>
DIGIT function strNDigitMicroTrace($_int)<br/>
FLOAT function intRoundUp($_float)<br/>
GENRE function фЖанрОтСлушателя($мВозможныеЖанры, $_сЖанрОтСлушателя)<br/>
GENRE function мЖанр_мЯзык_мТранскрипция($сВход) //inspired by Ferry Corsten and Armin van Buuren<br/>
GENRE function мФразы($_сФраза) /* Could be inputed by anyone and after that used in pfrase inspired Armin van Buuren */<br/>
GENRE  function сДляСравнения($с_Вход)<br/>
HIC function _Report($str)<br/>
HIC function arrAllEventIncomeParametrsDefault()<br/>
HIC function strGetDefaultLanguage()<br/>
MANY function фДубль($_м_оСтанция, $_оСтанция) // ifDoubles - will compare all genres of station and station name. <br/>
MANY function фУникальный($мОбработанныеСвойства, $_сТекущееСвойство)<br/>
О2О function мСобратьO2o($_сВход) // Слово<br/>
О2О function _DropTheSessionDust()<br/>
PHRASE function сНачДоСимвола($_сВход, $с_Символ='?') // Слово<br/>
PHRASE function сНачОтСимвола($_сВход, $с_Символ='?') // Слово<br/>
PHRASE function сНачОтДоСимвола($_сСтр, $_сОт, $_сДо, $_nu1BeginOffset=1)<br/>
PHRASE function сРеверс($_сСтр)<br/>
PHRASE function сКонцОтДоСимвола($_сСтр, $_сОт, $_сДо, $_nu1BeginOffset=1)<br/>
PHRASE function сКонцДоСимвола($_сСтр, $_сОт)<br/>
PHRASE function сДоСимвола($_сВход, $с_Символ='?') // Слово<br/>
PHRASE function сОтСимвола($_сВход, $с_Символ='?') // Слово<br/>
PHRASE function чРосХэш($_сВход) // <br/>
PHRASE function сДляСравнения($с_Вход)<br/>
PHRASE function мСобратьФразы($_сВход, $_сБолМал='Нетрог') //'Бол'/'Мал'/'Нетрог'/'МалДиректор'<br/>
PHRASE function сПреобразовать($_сСтрока, $_сНаправление="вСтроку") //:вСтроку/вКоманду<br/>
PHRASE function сКодировать($_сСтрокаДляКодирования, $_сДействие='к', $_сКлючь="HiFiIntelligentClub") //E or  /d<br/>
PHRASE function strEncode2($_str)<br/>
PHRASE function strEncode($_strString, $_strKey, $_strAct='e') //E or  /d<br/>
PHRASE function rmLb($_str)<br/>
PHRASE function bIzEvent($_strEvent, $_strRequest)<br/>
RCE function strParType($_strParName)<br/>
URL function strGetDomainName()<br/>
URL function strGetServerName()<br/>
/*function _ExitOnUndefunedAction($_strIncomeName)<br/>

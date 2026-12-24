## Enums

### ~~ActionExecutionState~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Error` | `Idle` | `Running` | `Success` | `Suspended` | `Unknown`

### ~~Byday~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Fr` | `Mo` | `Sa` | `Su` | `Th` | `Tu` | `We`

### ~~Byworkday~~

> ⚠️ **Deprecated**
> Use literal values.

The type of days on which the recurrence will be applied.

#### Enum keys

`Holidays` | `Off` | `Working`

### ~~CronTriggerType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Cron`

### ~~DavisEventNameMatch~~

> ⚠️ **Deprecated**
> Use literal values.

Davis event name must equal or contain the string provided.

#### Enum keys

`Contains` | `Equals`

### ~~DavisEventTriggerConfigType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`DavisEvent`

### ~~DavisProblemConfigProblemOpenDuration~~

> ⚠️ **Deprecated**
> Use literal values.

Minimum problem duration in minutes before the trigger fires.

#### Enum keys

`DavisProblemConfigProblemOpenDuration_10` | `DavisProblemConfigProblemOpenDuration_10080` | `DavisProblemConfigProblemOpenDuration_120` | `DavisProblemConfigProblemOpenDuration_1440` | `DavisProblemConfigProblemOpenDuration_15` | `DavisProblemConfigProblemOpenDuration_240` | `DavisProblemConfigProblemOpenDuration_30` | `DavisProblemConfigProblemOpenDuration_5` | `DavisProblemConfigProblemOpenDuration_60`

### ~~DavisProblemTriggerConfigType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`DavisProblem`

### ~~Direction~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Next` | `Previous`

### ~~Else~~

> ⚠️ **Deprecated**
> Use literal values.

Reaction if conditions are not met. SKIP: the task is skipped, which satisfies OK conditions of successors. STOP: the task is discarded, and so are its successors. Default: STOP.

#### Enum keys

`Skip` | `Stop`

### ~~EntityTagsMatch~~

> ⚠️ **Deprecated**
> Use literal values.

Event must match all or any of the entity tags.

#### Enum keys

`All` | `Any`

### ~~EventLogState~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Cancelled` | `Deactivated` | `Discarded` | `Error` | `Idle` | `Paused` | `Running` | `Skipped` | `Success` | `Waiting`

### ~~EventQueryTriggerConfigType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Event`

### ~~EventType~~

> ⚠️ **Deprecated**
> Use literal values.

Grail event type.

#### Enum keys

`Bizevents` | `DtSystemEvents` | `Events` | `SecurityEvents`

### ~~ExecutionState~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Cancelled` | `Error` | `Paused` | `Running` | `Success` | `Unknown`

### ~~FixedOffsetRulePreviewRuleType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`FixedOffset`

### ~~Freq~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Daily` | `Hourly` | `Minutely` | `Monthly` | `Secondly` | `Weekly` | `Yearly`

### ~~GetWorkflowsQueryOwnerType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Group` | `User`

### ~~GroupingRulePreviewRuleType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Grouping`

### ~~HmacSignatureEncoding~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Base64` | `Hex`

### ~~IntervalTriggerType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Interval`

### ~~MaintenanceWindowTriggerBehaviorType~~

> ⚠️ **Deprecated**
> Use literal values.

Specifies when to trigger based on maintenance window status.

#### Enum keys

`Always` | `Inside` | `Outside`

### ~~MatcherErrorField~~

> ⚠️ **Deprecated**
> Use literal values.

The input field holding the matcher text the finding belongs to.

#### Enum keys

`CustomFilter` | `Query`

### ~~Model~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`ActionExecution` | `Execution` | `TaskExecution`

### ~~OwnerType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Group` | `User`

### ~~RRulePreviewRuleType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Rrule`

### ~~RelativeOffsetRulePreviewRuleType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`RelativeOffset`

### ~~RuleType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`FixedOffset` | `Grouping` | `RelativeOffset` | `Rrule`

### ~~ScheduleInputType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Static`

### ~~TaskExecutionState~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`AwaitingApproval` | `Cancelled` | `Discarded` | `Error` | `Idle` | `PostProcessing` | `Running` | `Skipped` | `Success` | `Unknown` | `Waiting`

### ~~ThrottleLimitEventType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`EventTrigger` | `Workflow`

### ~~TimeTriggerType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Time`

### ~~Timezone~~

> ⚠️ **Deprecated**
> Use literal values.

IANA timezone name, e.g. `UTC` or `Europe/Vienna`.

#### Enum keys

`AfricaAbidjan` | `AfricaAccra` | `AfricaAddisAbaba` | `AfricaAlgiers` | `AfricaAsmara` | `AfricaAsmera` | `AfricaBamako` | `AfricaBangui` | `AfricaBanjul` | `AfricaBissau` | `AfricaBlantyre` | `AfricaBrazzaville` | `AfricaBujumbura` | `AfricaCairo` | `AfricaCasablanca` | `AfricaCeuta` | `AfricaConakry` | `AfricaDakar` | `AfricaDarEsSalaam` | `AfricaDjibouti` | `AfricaDouala` | `AfricaElAaiun` | `AfricaFreetown` | `AfricaGaborone` | `AfricaHarare` | `AfricaJohannesburg` | `AfricaJuba` | `AfricaKampala` | `AfricaKhartoum` | `AfricaKigali` | `AfricaKinshasa` | `AfricaLagos` | `AfricaLibreville` | `AfricaLome` | `AfricaLuanda` | `AfricaLubumbashi` | `AfricaLusaka` | `AfricaMalabo` | `AfricaMaputo` | `AfricaMaseru` | `AfricaMbabane` | `AfricaMogadishu` | `AfricaMonrovia` | `AfricaNairobi` | `AfricaNdjamena` | `AfricaNiamey` | `AfricaNouakchott` | `AfricaOuagadougou` | `AfricaPortoNovo` | `AfricaSaoTome` | `AfricaTimbuktu` | `AfricaTripoli` | `AfricaTunis` | `AfricaWindhoek` | `AmericaAdak` | `AmericaAnchorage` | `AmericaAnguilla` | `AmericaAntigua` | `AmericaAraguaina` | `AmericaArgentinaBuenosAires` | `AmericaArgentinaCatamarca` | `AmericaArgentinaComodRivadavia` | `AmericaArgentinaCordoba` | `AmericaArgentinaJujuy` | `AmericaArgentinaLaRioja` | `AmericaArgentinaMendoza` | `AmericaArgentinaRioGallegos` | `AmericaArgentinaSalta` | `AmericaArgentinaSanJuan` | `AmericaArgentinaSanLuis` | `AmericaArgentinaTucuman` | `AmericaArgentinaUshuaia` | `AmericaAruba` | `AmericaAsuncion` | `AmericaAtikokan` | `AmericaAtka` | `AmericaBahia` | `AmericaBahiaBanderas` | `AmericaBarbados` | `AmericaBelem` | `AmericaBelize` | `AmericaBlancSablon` | `AmericaBoaVista` | `AmericaBogota` | `AmericaBoise` | `AmericaBuenosAires` | `AmericaCambridgeBay` | `AmericaCampoGrande` | `AmericaCancun` | `AmericaCaracas` | `AmericaCatamarca` | `AmericaCayenne` | `AmericaCayman` | `AmericaChicago` | `AmericaChihuahua` | `AmericaCiudadJuarez` | `AmericaCoralHarbour` | `AmericaCordoba` | `AmericaCostaRica` | `AmericaCoyhaique` | `AmericaCreston` | `AmericaCuiaba` | `AmericaCuracao` | `AmericaDanmarkshavn` | `AmericaDawson` | `AmericaDawsonCreek` | `AmericaDenver` | `AmericaDetroit` | `AmericaDominica` | `AmericaEdmonton` | `AmericaEirunepe` | `AmericaElSalvador` | `AmericaEnsenada` | `AmericaFortNelson` | `AmericaFortWayne` | `AmericaFortaleza` | `AmericaGlaceBay` | `AmericaGodthab` | `AmericaGooseBay` | `AmericaGrandTurk` | `AmericaGrenada` | `AmericaGuadeloupe` | `AmericaGuatemala` | `AmericaGuayaquil` | `AmericaGuyana` | `AmericaHalifax` | `AmericaHavana` | `AmericaHermosillo` | `AmericaIndianaIndianapolis` | `AmericaIndianaKnox` | `AmericaIndianaMarengo` | `AmericaIndianaPetersburg` | `AmericaIndianaTellCity` | `AmericaIndianaVevay` | `AmericaIndianaVincennes` | `AmericaIndianaWinamac` | `AmericaIndianapolis` | `AmericaInuvik` | `AmericaIqaluit` | `AmericaJamaica` | `AmericaJujuy` | `AmericaJuneau` | `AmericaKentuckyLouisville` | `AmericaKentuckyMonticello` | `AmericaKnoxIn` | `AmericaKralendijk` | `AmericaLaPaz` | `AmericaLima` | `AmericaLosAngeles` | `AmericaLouisville` | `AmericaLowerPrinces` | `AmericaMaceio` | `AmericaManagua` | `AmericaManaus` | `AmericaMarigot` | `AmericaMartinique` | `AmericaMatamoros` | `AmericaMazatlan` | `AmericaMendoza` | `AmericaMenominee` | `AmericaMerida` | `AmericaMetlakatla` | `AmericaMexicoCity` | `AmericaMiquelon` | `AmericaMoncton` | `AmericaMonterrey` | `AmericaMontevideo` | `AmericaMontreal` | `AmericaMontserrat` | `AmericaNassau` | `AmericaNewYork` | `AmericaNipigon` | `AmericaNome` | `AmericaNoronha` | `AmericaNorthDakotaBeulah` | `AmericaNorthDakotaCenter` | `AmericaNorthDakotaNewSalem` | `AmericaNuuk` | `AmericaOjinaga` | `AmericaPanama` | `AmericaPangnirtung` | `AmericaParamaribo` | `AmericaPhoenix` | `AmericaPortAuPrince` | `AmericaPortOfSpain` | `AmericaPortoAcre` | `AmericaPortoVelho` | `AmericaPuertoRico` | `AmericaPuntaArenas` | `AmericaRainyRiver` | `AmericaRankinInlet` | `AmericaRecife` | `AmericaRegina` | `AmericaResolute` | `AmericaRioBranco` | `AmericaRosario` | `AmericaSantaIsabel` | `AmericaSantarem` | `AmericaSantiago` | `AmericaSantoDomingo` | `AmericaSaoPaulo` | `AmericaScoresbysund` | `AmericaShiprock` | `AmericaSitka` | `AmericaStBarthelemy` | `AmericaStJohns` | `AmericaStKitts` | `AmericaStLucia` | `AmericaStThomas` | `AmericaStVincent` | `AmericaSwiftCurrent` | `AmericaTegucigalpa` | `AmericaThule` | `AmericaThunderBay` | `AmericaTijuana` | `AmericaToronto` | `AmericaTortola` | `AmericaVancouver` | `AmericaVirgin` | `AmericaWhitehorse` | `AmericaWinnipeg` | `AmericaYakutat` | `AmericaYellowknife` | `AntarcticaCasey` | `AntarcticaDavis` | `AntarcticaDumontDUrville` | `AntarcticaMacquarie` | `AntarcticaMawson` | `AntarcticaMcMurdo` | `AntarcticaPalmer` | `AntarcticaRothera` | `AntarcticaSouthPole` | `AntarcticaSyowa` | `AntarcticaTroll` | `AntarcticaVostok` | `ArcticLongyearbyen` | `AsiaAden` | `AsiaAlmaty` | `AsiaAmman` | `AsiaAnadyr` | `AsiaAqtau` | `AsiaAqtobe` | `AsiaAshgabat` | `AsiaAshkhabad` | `AsiaAtyrau` | `AsiaBaghdad` | `AsiaBahrain` | `AsiaBaku` | `AsiaBangkok` | `AsiaBarnaul` | `AsiaBeirut` | `AsiaBishkek` | `AsiaBrunei` | `AsiaCalcutta` | `AsiaChita` | `AsiaChoibalsan` | `AsiaChongqing` | `AsiaChungking` | `AsiaColombo` | `AsiaDacca` | `AsiaDamascus` | `AsiaDhaka` | `AsiaDili` | `AsiaDubai` | `AsiaDushanbe` | `AsiaFamagusta` | `AsiaGaza` | `AsiaHarbin` | `AsiaHebron` | `AsiaHoChiMinh` | `AsiaHongKong` | `AsiaHovd` | `AsiaIrkutsk` | `AsiaIstanbul` | `AsiaJakarta` | `AsiaJayapura` | `AsiaJerusalem` | `AsiaKabul` | `AsiaKamchatka` | `AsiaKarachi` | `AsiaKashgar` | `AsiaKathmandu` | `AsiaKatmandu` | `AsiaKhandyga` | `AsiaKolkata` | `AsiaKrasnoyarsk` | `AsiaKualaLumpur` | `AsiaKuching` | `AsiaKuwait` | `AsiaMacao` | `AsiaMacau` | `AsiaMagadan` | `AsiaMakassar` | `AsiaManila` | `AsiaMuscat` | `AsiaNicosia` | `AsiaNovokuznetsk` | `AsiaNovosibirsk` | `AsiaOmsk` | `AsiaOral` | `AsiaPhnomPenh` | `AsiaPontianak` | `AsiaPyongyang` | `AsiaQatar` | `AsiaQostanay` | `AsiaQyzylorda` | `AsiaRangoon` | `AsiaRiyadh` | `AsiaSaigon` | `AsiaSakhalin` | `AsiaSamarkand` | `AsiaSeoul` | `AsiaShanghai` | `AsiaSingapore` | `AsiaSrednekolymsk` | `AsiaTaipei` | `AsiaTashkent` | `AsiaTbilisi` | `AsiaTehran` | `AsiaTelAviv` | `AsiaThimbu` | `AsiaThimphu` | `AsiaTokyo` | `AsiaTomsk` | `AsiaUjungPandang` | `AsiaUlaanbaatar` | `AsiaUlanBator` | `AsiaUrumqi` | `AsiaUstNera` | `AsiaVientiane` | `AsiaVladivostok` | `AsiaYakutsk` | `AsiaYangon` | `AsiaYekaterinburg` | `AsiaYerevan` | `AtlanticAzores` | `AtlanticBermuda` | `AtlanticCanary` | `AtlanticCapeVerde` | `AtlanticFaeroe` | `AtlanticFaroe` | `AtlanticJanMayen` | `AtlanticMadeira` | `AtlanticReykjavik` | `AtlanticSouthGeorgia` | `AtlanticStHelena` | `AtlanticStanley` | `AustraliaAct` | `AustraliaAdelaide` | `AustraliaBrisbane` | `AustraliaBrokenHill` | `AustraliaCanberra` | `AustraliaCurrie` | `AustraliaDarwin` | `AustraliaEucla` | `AustraliaHobart` | `AustraliaLhi` | `AustraliaLindeman` | `AustraliaLordHowe` | `AustraliaMelbourne` | `AustraliaNorth` | `AustraliaNsw` | `AustraliaPerth` | `AustraliaQueensland` | `AustraliaSouth` | `AustraliaSydney` | `AustraliaTasmania` | `AustraliaVictoria` | `AustraliaWest` | `AustraliaYancowinna` | `BrazilAcre` | `BrazilDeNoronha` | `BrazilEast` | `BrazilWest` | `CanadaAtlantic` | `CanadaCentral` | `CanadaEastern` | `CanadaMountain` | `CanadaNewfoundland` | `CanadaPacific` | `CanadaSaskatchewan` | `CanadaYukon` | `Cet` | `ChileContinental` | `ChileEasterIsland` | `Cst6Cdt` | `Cuba` | `Eet` | `Egypt` | `Eire` | `Est` | `Est5Edt` | `EtcGmt` | `EtcGmt0` | `EtcGmt_m0` | `EtcGmt_m1` | `EtcGmt_m10` | `EtcGmt_m11` | `EtcGmt_m12` | `EtcGmt_m13` | `EtcGmt_m14` | `EtcGmt_m2` | `EtcGmt_m3` | `EtcGmt_m4` | `EtcGmt_m5` | `EtcGmt_m6` | `EtcGmt_m7` | `EtcGmt_m8` | `EtcGmt_m9` | `EtcGmt_p0` | `EtcGmt_p1` | `EtcGmt_p10` | `EtcGmt_p11` | `EtcGmt_p12` | `EtcGmt_p2` | `EtcGmt_p3` | `EtcGmt_p4` | `EtcGmt_p5` | `EtcGmt_p6` | `EtcGmt_p7` | `EtcGmt_p8` | `EtcGmt_p9` | `EtcGreenwich` | `EtcUct` | `EtcUniversal` | `EtcUtc` | `EtcZulu` | `EuropeAmsterdam` | `EuropeAndorra` | `EuropeAstrakhan` | `EuropeAthens` | `EuropeBelfast` | `EuropeBelgrade` | `EuropeBerlin` | `EuropeBratislava` | `EuropeBrussels` | `EuropeBucharest` | `EuropeBudapest` | `EuropeBusingen` | `EuropeChisinau` | `EuropeCopenhagen` | `EuropeDublin` | `EuropeGibraltar` | `EuropeGuernsey` | `EuropeHelsinki` | `EuropeIsleOfMan` | `EuropeIstanbul` | `EuropeJersey` | `EuropeKaliningrad` | `EuropeKiev` | `EuropeKirov` | `EuropeKyiv` | `EuropeLisbon` | `EuropeLjubljana` | `EuropeLondon` | `EuropeLuxembourg` | `EuropeMadrid` | `EuropeMalta` | `EuropeMariehamn` | `EuropeMinsk` | `EuropeMonaco` | `EuropeMoscow` | `EuropeNicosia` | `EuropeOslo` | `EuropeParis` | `EuropePodgorica` | `EuropePrague` | `EuropeRiga` | `EuropeRome` | `EuropeSamara` | `EuropeSanMarino` | `EuropeSarajevo` | `EuropeSaratov` | `EuropeSimferopol` | `EuropeSkopje` | `EuropeSofia` | `EuropeStockholm` | `EuropeTallinn` | `EuropeTirane` | `EuropeTiraspol` | `EuropeUlyanovsk` | `EuropeUzhgorod` | `EuropeVaduz` | `EuropeVatican` | `EuropeVienna` | `EuropeVilnius` | `EuropeVolgograd` | `EuropeWarsaw` | `EuropeZagreb` | `EuropeZaporozhye` | `EuropeZurich` | `Gb` | `GbEire` | `Gmt` | `Gmt0` | `Gmt_m0` | `Gmt_p0` | `Greenwich` | `Hongkong` | `Hst` | `Iceland` | `IndianAntananarivo` | `IndianChagos` | `IndianChristmas` | `IndianCocos` | `IndianComoro` | `IndianKerguelen` | `IndianMahe` | `IndianMaldives` | `IndianMauritius` | `IndianMayotte` | `IndianReunion` | `Iran` | `Israel` | `Jamaica` | `Japan` | `Kwajalein` | `Libya` | `Met` | `MexicoBajaNorte` | `MexicoBajaSur` | `MexicoGeneral` | `Mst` | `Mst7Mdt` | `Navajo` | `Nz` | `NzChat` | `PacificApia` | `PacificAuckland` | `PacificBougainville` | `PacificChatham` | `PacificChuuk` | `PacificEaster` | `PacificEfate` | `PacificEnderbury` | `PacificFakaofo` | `PacificFiji` | `PacificFunafuti` | `PacificGalapagos` | `PacificGambier` | `PacificGuadalcanal` | `PacificGuam` | `PacificHonolulu` | `PacificJohnston` | `PacificKanton` | `PacificKiritimati` | `PacificKosrae` | `PacificKwajalein` | `PacificMajuro` | `PacificMarquesas` | `PacificMidway` | `PacificNauru` | `PacificNiue` | `PacificNorfolk` | `PacificNoumea` | `PacificPagoPago` | `PacificPalau` | `PacificPitcairn` | `PacificPohnpei` | `PacificPonape` | `PacificPortMoresby` | `PacificRarotonga` | `PacificSaipan` | `PacificSamoa` | `PacificTahiti` | `PacificTarawa` | `PacificTongatapu` | `PacificTruk` | `PacificWake` | `PacificWallis` | `PacificYap` | `Poland` | `Portugal` | `Prc` | `Pst8Pdt` | `Roc` | `Rok` | `Singapore` | `Turkey` | `Uct` | `Universal` | `UsAlaska` | `UsAleutian` | `UsArizona` | `UsCentral` | `UsEastIndiana` | `UsEastern` | `UsHawaii` | `UsIndianaStarke` | `UsMichigan` | `UsMountain` | `UsPacific` | `UsSamoa` | `Utc` | `WSu` | `Wet` | `Zulu`

### ~~TriggerOn~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Close` | `Open` | `OpenAndClose`

### ~~TriggerOnUpdateFields~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`DtDavisAffectedUsersCount` | `DtDavisImpactLevel` | `EventCategory` | `EventSeverity` | `RootCauseEntityId` | `SmartscapeAffectedEntities`

### ~~TriggerSubType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Cron` | `Custom` | `DavisEvent` | `DavisProblem` | `FixedInterval` | `TimeOfDay`

### ~~TriggerType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Event` | `Manual` | `Schedule` | `Workflow`

### ~~ValidationMethod~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`HmacSha256` | `Slack` | `Static`

### ~~WeekdaysNamesItem~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Fr` | `Mo` | `Sa` | `Su` | `Th` | `Tu` | `We`

### ~~WeekdaysValuesItem~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`WeekdaysValues_1` | `WeekdaysValues_2` | `WeekdaysValues_3` | `WeekdaysValues_4` | `WeekdaysValues_5` | `WeekdaysValues_6` | `WeekdaysValues_7`

### ~~Wkst~~

> ⚠️ **Deprecated**
> Use literal values.

The week start day.

#### Enum keys

`Fr` | `Mo` | `Sa` | `Su` | `Th` | `Tu` | `We`

### ~~WorkflowTemplateConnectionInputType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`Connection`

### ~~WorkflowTemplateUserInputDataType~~

> ⚠️ **Deprecated**
> Use literal values.

Data type of the entered value. Only 'string' is supported.

#### Enum keys

`String`

### ~~WorkflowTemplateUserInputType~~

> ⚠️ **Deprecated**
> Use literal values.

#### Enum keys

`UserInput`

### ~~WorkflowType~~

> ⚠️ **Deprecated**
> Use literal values.

Represents a Workflow type.

#### Enum keys

`Simple` | `Standard`

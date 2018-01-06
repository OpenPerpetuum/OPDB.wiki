# Introduction

The Perpetuum database is stored into an MSSQL database found in `<Data Root>\data\database.mdf`.

# Tables

There are 268 tables in the Database.

|#|Name|Description|
|-|----|-----------|
|1|[techlineincrement](techlineincrement)|???|
|2|[settings](settings)|General server settings.|
|3|[mininglog](mininglog)|A log of all mining operations that has ever happened.|
|4|[packageitems](packageitems)|???|
|5|[steamkeyscomp](steamkeyscomp)|???|
|6|[corporationApplication](corporationApplication)|???|
|7|[corporationdocuments](corporationdocuments)|???|
|8|[enablerextensions](enablerextensions)|???|
|9|[relays](relays)|???|
|10|[dynamiccalibrationtemplates](dynamiccalibrationtemplates)|???|
|11|[extensionprerequire](extensionprerequire)|???|
|12|[charactertransactions](charactertransactions)|???|
|13|[itemscore](itemscore)|???|
|14|[intrusionsapdeploylog](intrusionsapdeploylog)|???|
|15|[ownerincome](ownerincome)|???|
|16|[lootitems](lootitems)|???|
|17|[npcspawn](npcspawn)|NPC parent collection of npcpresences.  Generally used to assign all npcs to zone.|
|18|[passablemappoints](passablemappoints)|???|
|19|[missiontargets](missiontargets)|???|
|20|[extensioncategories](extensioncategories)|???|
|21|[techtree](techtree)|???|
|22|[techlinemember](techlinemember)|???|
|23|[channelbans](channelbans)|???|
|24|[extensionpointworklog](extensionpointworklog)|???|
|25|[minerals](minerals)|All raw materials|
|26|[techline](techline)|???|
|27|[artifacts](artifacts)|???|
|28|[artifactspawninfo](artifactspawninfo)|???|
|29|[terraformprojects](terraformprojects)|???|
|30|[bulletins](bulletins)|A list of all corporation bulletins. Each bulletin's contents can be found in `bulletinentries`|
|31|[extensionpoints](extensionpoints)|???|
|32|[mineralnodes](mineralnodes)|???|
|33|[robotassembler](robotassembler)|???|
|34|[missiongrind](missiongrind)|???|
|35|[pbstrash](pbstrash)|???|
|36|[robotsetup](robotsetup)|???|
|37|[foreignKeys](foreignKeys)|???|
|38|[facilitymap](facilitymap)|???|
|39|[charactersparks](charactersparks)|???|
|40|[cw_race](cw_race)|???|
|41|[vendorpresets](vendorpresets)|???|
|42|[missiontolocation](missiontolocation)|???|
|43|[missionparticipants](missionparticipants)|???|
|44|[productionlines](productionlines)|???|
|45|[characterhighscore](characterhighscore)|???|
|46|[teleportdescriptions](teleportdescriptions)|???|
|47|[paypal_transactions_history](paypal_transactions_history)|Literally what the name implies. (Contains a log of PayPal transactions for players buying ICE or Perpetuum Credits)|
|48|[effectcategories](effectcategories)|???|
|49|[terraformprojectregistration](terraformprojectregistration)|???|
|50|[view_itemresearchlevels](view_itemresearchlevels)|???|
|51|[view_prototypes](view_prototypes)|???|
|52|[insurance](insurance)|???|
|53|[sparks](sparks)|???|
|54|[paymentproducts](paymentproducts)|???|
|55|[defaultfieldscalculation](defaultfieldscalculation)|???|
|56|[transportassignments](transportassignments)|???|
|57|[hardwareinfo](hardwareinfo)|???|
|58|[corporationrolehistory](corporationrolehistory)|???|
|59|[techtreeunlockednodes](techtreeunlockednodes)|???|
|60|[accounts](accounts)|A table containing all personal account data.|
|61|[missionconstants](missionconstants)|???|
|62|[runningproductionreserveditem](runningproductionreserveditem)|???|
|63|[marketaverageprices](marketaverageprices)|???|
|64|[intrusionsitelog](intrusionsitelog)|???|
|65|[rarematerials](rarematerials)|???|
|66|[techtreelog](techtreelog)|???|
|67|[zoneentities](zoneentities)|???|
|68|[corporations](corporations)|???|
|69|[trainingrewards](trainingrewards)|???|
|70|[characterreimburselog](characterreimburselog)|???|
|71|[missiontargettypes](missiontargettypes)|???|
|72|[transportassignmentslog](transportassignmentslog)|???|
|73|[channels](channels)|???|
|74|[lotteryitemweights](lotteryitemweights)|???|
|75|[itemprices](itemprices)|???|
|76|[mineralconfigs](mineralconfigs)|Ore field spawn parameters|
|77|[missionspotinfo](missionspotinfo)|???|
|78|[intrusionsitemessagelog](intrusionsitemessagelog)|???|
|79|[techtreegroups](techtreegroups)|???|
|80|[charactermessages](charactermessages)|???|
|81|[tiertypes](tiertypes)|Enumeration table for the types of tiers.|
|82|[missionstandingchange](missionstandingchange)|???|
|83|[marketitems](marketitems)|???|
|84|[containerlog](containerlog)|???|
|85|[accountextensionbought](accountextensionbought)|???|
|86|[entitytemplates](entitytemplates)|???|
|87|[techtreenodeprices](techtreenodeprices)|???|
|88|[intrusiondockingrightslog](intrusiondockingrightslog)|???|
|89|[techtreepoints](techtreepoints)|???|
|90|[siegeitems](siegeitems)|???|
|91|[vendorpresetvalues](vendorpresetvalues)|???|
|92|[techtreepointtypes](techtreepointtypes)|???|
|93|[news](news)|Announcements/news|
|94|[components](components)|???|
|95|[accountextensionspent](accountextensionspent)|???|
|96|[npccontaineritems](npccontaineritems)|???|
|97|[bulletinentries](bulletinentries)|???|
|98|[plantrules](plantrules)|Associates plantrules.txt to zones|
|99|[countries](countries)|???|
|100|[npcrandomflockpool](npcrandomflockpool)|???|
|101|[missionlog](missionlog)|???|
|102|[characternotes](characternotes)|???|
|103|[npcpoolpresetvalues](npcpoolpresetvalues)|???|
|104|[slotFlags](slotFlags)|???|
|105|[missionbonus](missionbonus)|???|
|106|[decorcategories](decorcategories)|???|
|107|[itemshoppresets](itemshoppresets)|Syndicate Shop 'templates'|
|108|[npcsafespawnpoints](npcsafespawnpoints)|???|
|109|[accountcampaignitems](accountcampaignitems)|???|
|110|[gameglobals](gameglobals)|???|
|111|[calibrationdefaults](calibrationdefaults)|Base CT defintions|
|112|[corporationtransactions](corporationtransactions)|???|
|113|[hostconfig](hostconfig)|???|
|114|[extensionsubscription](extensionsubscription)|???|
|115|[itemshoplocations](itemshoplocations)|???|
|116|[npcflock](npcflock)|A collection of 1 type of npc|
|117|[missions](missions)|???|
|118|[campaigns](campaigns)|???|
|119|[traceips](traceips)|???|
|120|[missionstartitem](missionstartitem)|???|
|121|[modulepropertymodifiers](modulepropertymodifiers)|???|
|122|[serverinfo](serverinfo)|???|
|123|[corporationleave](corporationleave)|???|
|124|[gang](gang)|???|
|125|[alliancemembers](alliancemembers)|A table containing the membership status of corporations in alliances.|
|126|[zoneuserentities](zoneuserentities)|???|
|127|[intrusionproductionstack](intrusionproductionstack)|???|
|128|[npcpresence](npcpresence)|A collection of npcflocks|
|129|[campaigngoodiepacks](campaigngoodiepacks)|???|
|130|[savedeffects](savedeffects)|???|
|131|[missionenterpoints](missionenterpoints)|???|
|132|[pbslog](pbslog)|???|
|133|[intrusionproductionlog](intrusionproductionlog)|???|
|134|[npcpoolpresets](npcpoolpresets)|???|
|135|[locktest](locktest)|???|
|136|[accountcreditqueue](accountcreditqueue)|???|
|137|[corporationlog](corporationlog)|???|
|138|[attributeFlags](attributeFlags)|A enumeration table of attribute flags.|
|139|[vendors](vendors)|Markets|
|140|[missionrequiredextensions](missionrequiredextensions)|???|
|141|[accountextensionpenalty](accountextensionpenalty)|???|
|142|[beams](beams)|A list of all beams in the game.|
|143|[accountredeemableitems](accountredeemableitems)|???|
|144|[missionissuer](missionissuer)|???|
|145|[runningproduction](runningproduction)|???|
|146|[missionrequiredstanding](missionrequiredstanding)|???|
|147|[intrusioneffectlog](intrusioneffectlog)|???|
|148|[corporationceotakeover](corporationceotakeover)|???|
|149|[robotsavedeffects](robotsavedeffects)|???|
|150|[yellowpages](yellowpages)|???|
|151|[voteentries](voteentries)|???|
|152|[steamkeys](steamkeys)|???|
|153|[icetracker](icetracker)|???|
|154|[robotfittingpresets](robotfittingpresets)|???|
|155|[giftloots](giftloots)|???|
|156|[itemshop](itemshop)|Syndicate shops|
|157|[corporationnamehistory](corporationnamehistory)|???|
|158|[missionrewards](missionrewards)|???|
|159|[sparkextensions](sparkextensions)|???|
|160|[categoryFlags](categoryFlags)|???|
|161|[randomView](randomView)|???|
|162|[votes](votes)|???|
|163|[robottemplates](robottemplates)|NPC fitting defintions|
|164|[intrusionsaps](intrusionsaps)|???|
|165|[intrusionloot](intrusionloot)|???|
|166|[corporationdocumentregistration](corporationdocumentregistration)|???|
|167|[markettaxlog](markettaxlog)|???|
|168|[missiontoagent](missiontoagent)|???|
|169|[gangmembers](gangmembers)|???|
|170|[entitystorage](entitystorage)|???|
|171|[zonesectors](zonesectors)|???|
|172|[storeitems](storeitems)|???|
|173|[environmentdescription](environmentdescription)|???|
|174|[corporationhistory](corporationhistory)|???|
|175|[pbsreimburse](pbsreimburse)|???|
|176|[effectdefaultmodifiers](effectdefaultmodifiers)|???|
|177|[characterextensions](characterextensions)|???|
|178|[missiontypes](missiontypes)|???|
|179|[robottemplaterelation](robottemplaterelation)|Association of NPC entitydefault and NPC robottemplate|
|180|[characternickhistory](characternickhistory)|???|
|181|[intrusionsitestabilitythreshold](intrusionsitestabilitythreshold)|???|
|182|[cw_corporation_extension](cw_corporation_extension)|???|
|183|[traceroutelog](traceroutelog)|???|
|184|[missionpayoutlog](missionpayoutlog)|???|
|185|[extensionpointpenalty](extensionpointpenalty)|???|
|186|[cw_school_extension](cw_school_extension)|???|
|187|[mineralscan](mineralscan)|???|
|188|[chassisbonus](chassisbonus)|???|
|189|[aggregatemodifiers](aggregatemodifiers)|Aggregatefield's that modify other aggFields (extension effects, etc.)|
|190|[missionrequiredmissions](missionrequiredmissions)|???|
|191|[charactersocial](charactersocial)|???|
|192|[missiontargetslog](missiontargetslog)|???|
|193|[centralbanktransactions](centralbanktransactions)|???|
|194|[centralbanklog](centralbanklog)|???|
|195|[storecategories](storecategories)|???|
|196|[pollchoices](pollchoices)|???|
|197|[cw_school](cw_school)|???|
|198|[polls](polls)|???|
|199|[insuranceprices](insuranceprices)|???|
|200|[mtproductprices](mtproductprices)|???|
|201|[extensionremovelog](extensionremovelog)|???|
|202|[trainingartifacts](trainingartifacts)|???|
|203|[missionagents](missionagents)|???|
|204|[cw_spark_extension](cw_spark_extension)|???|
|205|[cw_major](cw_major)|???|
|206|[entities](entities)|A list of all Entities that are in the game, stored anywhere.|
|207|[cmails](cmails)|???|
|208|[marketaveragesbycomponent](marketaveragesbycomponent)|???|
|209|[cw_corporation](cw_corporation)|???|
|210|[entitydefaults](entitydefaults)|Definitions of all Entities in the game.|
|211|[cw_spark](cw_spark)|???|
|212|[definitionconfigunits](definitionconfigunits)|???|
|213|[aggregatefields](aggregatefields)|Property attribute of an AggregateValue|
|214|[reimbursementlog](reimbursementlog)|???|
|215|[cw_major_extension](cw_major_extension)|???|
|216|[characterkillreports](characterkillreports)|???|
|217|[missionlocations](missionlocations)|???|
|218|[effects](effects)|???|
|219|[killreports](killreports)|???|
|220|[definitionconfig](definitionconfig)|???|
|221|[accountonlinetime](accountonlinetime)|A log of all accounts' last login/current playtime.|
|222|[combatlog](combatlog)|???|
|223|[plantdamagetype](plantdamagetype)|???|
|224|[aggregatevalues](aggregatevalues)|Value of parameters of some Entitydefault|
|225|[intrusionsites](intrusionsites)|???|
|226|[npckills](npckills)|???|
|227|[connectedips](connectedips)|???|
|228|[productionduration](productionduration)|???|
|229|[epforactivitylog](epforactivitylog)|???|
|230|[accounttransactionlog](accounttransactionlog)|???|
|231|[missiontargetsarchive](missiontargetsarchive)|???|
|232|[npcloot](npcloot)|???|
|233|[cw_race_extension](cw_race_extension)|???|
|234|[pbsconnections](pbsconnections)|???|
|235|[standings](standings)|???|
|236|[itemresearchlevels](itemresearchlevels)|???|
|237|[pbsregisteredmembers](pbsregisteredmembers)|???|
|238|[npcflockloot](npcflockloot)|???|
|239|[nstemplates](nstemplates)|???|
|240|[extensions](extensions)|???|
|241|[corporationmembers](corporationmembers)|???|
|242|[decor](decor)|A table defining all the decorations currently on the field.|
|243|[prototypes](prototypes)|???|
|244|[transportassignmenttimes](transportassignmenttimes)|???|
|245|[accountpremiumpackages](accountpremiumpackages)|???|
|246|[standinglog](standinglog)|???|
|247|[usercount](usercount)|???|
|248|[artifactloot](artifactloot)|???|
|249|[entitytrash](entitytrash)|???|
|250|[nspoolmembers](nspoolmembers)|???|
|251|[charactersettings](charactersettings)|???|
|252|[newscategories](newscategories)|???|
|253|[alliances](alliances)|Megacorps|
|254|[productionlog](productionlog)|???|
|255|[nspools](nspools)|???|
|256|[corporationdocumentconfig](corporationdocumentconfig)|???|
|257|[characternpcdeath](characternpcdeath)|???|
|258|[pollanswers](pollanswers)|???|
|259|[transactiontypes](transactiontypes)|???|
|260|[beamassignment](beamassignment)|A list of all active beams on the field|
|261|[nspoolrelation](nspoolrelation)|???|
|262|[characters](characters)|Contains all common/non-branched character information.|
|263|[channelmembers](channelmembers)|???|
|264|[zones](zones)|An enumeration table of the islands in the game.|
|265|[artifacttypes](artifacttypes)|???|
|266|[packages](packages)|???|
|267|[productiondecalibration](productiondecalibration)|???|
|268|[charactersparkteleports](charactersparkteleports)|???|

# Stored Procedures

|#|Name|Description|
|-|----|-----------|
|1|[startup_standalone](startup_standalone)|Invoked by bootstrapper on init|

[Here's a template for the database table info pages.](template_dbtable)

Edit: Sick of the tables in the wrong order? [Use this](https://github.com/Mottie/GitHub-userscripts/wiki/GitHub-sort-content). (Requres [TamperMonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en) or any Userscript add-on.)
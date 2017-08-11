# Background
The Norwegian Polar Institute Expedition Database is a tool for keeping long term track of NPI’s expeditions. The database is a reporting tool, not a planning tool, i.e. data is to be entered into the database after the expedition has taken place. The database will be used for presenting NPI expeditions to the outside world, and for reporting to our owners, Office of the Auditor General in Norway (Riksrevisjonen) and others asking about our activities. We also deliver all cruise data to [IMR](https://www.imr.no/nn-no)/[SeaDataNet](http://www.seadatanet.org/) as a part of a larger, international cooperation.

The field- or cruise leader is responsible for entering and completing the field for his/hers field activity. According to SeaDataNet, the expedition report should be submitted to the National Oceanographic Data Centre (NODC, here Institute of Marine Research) no later than two weeks after the cruise. All fields in the database should be completed as long as they are relevant to the activity. 

**The database are only taking care of activities for NPI personell, i.e. employees from NPI.**

When the field activity entry is published, all information will be available to the outside world, except personal information (individual persons and time periods).

In addition to the expedition database, NPI have a separate database for the two research stations: the Sverdrup Research Station in Ny-Ålesund and Troll Research Station in Dronning Maud Land. OLA staff will deliver the information for Troll station, while we work with RiS database to harvest information about stays in Ny-Ålesund to our system. So, as of now, you do not have to include information in the expedition database for days spent at one of these two stations. But note, if you have a combined stay, f.ex. in Ny-Ålesund and out in the field, you have to include the days in the field in this database. 


# Login
To enter a new entry in the database or to edit a draft entry, start by logging in to 
[Norwegian Polar Institute Expedition Database](https://data.npolar.no/expedition). Use the "user menu" button located in the upper right corner (se picture below).

[[https://github.com/npolar/npdc-expedition/blob/master/docs/img/800px-Expedition_login_small.png | alt="How to login"]]

If you do not have a data.npolar.no account, choose the "user menu" icon, write your e-mail address and choose the "email code"-button. You should then receive a one-time password and a link to update your password by email. If you know your login name but have forgotten your password, you can also use the button "email code". 

If you do not see any green buttons to the right at all when you should be logged in, you are either not logged in or something is wrong. By hovering over the "user menu" button, you should see your login name as a check. If you only see "User menu", try to log in again. If you still do not succeed, [contact us](https://github.com/npolar/npdc-expedition/wiki/helpfile#contact).

# Get started
Go to the homepage, [Norwegian Polar Institute Expedition Database](https://data.npolar.no/expedition). To enter a new entry, choose "New", the green "+"-icon button in the top right corner (see screenshot below).

[[https://github.com/npolar/npdc-expedition/blob/master/docs/img/800px-Expedition_new_small.png |alt="Use new button"]]

To edit an existing record not yet submitted, select the entry and open the listing for this entry. Choose "Edit”, the green button in the right corner with a pencil-icon. When you are on the edit page, you can save your data by using the green "Save" button to the right with a disk symbol.

[[https://github.com/npolar/npdc-expedition/blob/master/docs/img/800px-Save_add_expend_small.png |alt="Use save button"]]

You can add a new entry by clicking on the blue "+"-symbol or expand an already created entry by clicking on the "v" symbol. Similarly, you can delete an entry or move it down in the list by using the "three lines"-symbol (see picture above).

You can switch between tabs as you wish without saving, but you should save from time to time not to loose data. After you have saved the information, the first tab page will appear again.

On the last tab, "Edits", unless you set "draft (not visible to Internet users)" to "yes" and save, the entry will be visible to Internet users.


# Tabs

## Expedition
The first tab contains overview information.
 
**Expedition name:** Name of the expedition. Please pay extra attention when making the title. Make a title that is understandable to everybody, and avoid abbreviations.  

**Type of expedition:** Either cruise or field work

**Summary:** Write a short summary of the activity. This should describe your activity in few words to the outside world. 

**Departure date:** Date when you are starting the expedition.

**Return date:** Last day of expedition.

**Departure placename:** Name of place where you start the expedition.

**Return placename:** Name of place where you end the expedition. 

**Platforms:** Choose a platform from the select list. If the platform is a ship, include vessel name: In some cases also platforms other than ships could have a name. Cruise responsible is only applicable for Kronprins Haakon: Please add who was responsible for the cruise, usually the Norwegian Polar Institute, Institute of Marine Research or the Arctic University of Norway. 

## Activities

**Part of research program:** Name the research program if there is one. This is an entry under development, so you do not have to pay attention to it jet. 

**Activity:**
**Activity type:** Classify the activity type.

**Activity title:** Name the research project, logistics activity etc.

**Activity link:** If the activity has a link, f.ex. a project home page, include it here. Please also include protocol before the link itself, f.ex. 'http://', 'https://' or 'ftp://', example 'https://data.npolar.no'. The link is autogenerated in the entry listing page, so if you do not include the protocol, it will not work in the listing.

**Topics:** Select all the topics that applies.


## People
All NPI employees participating must be registered, as we will summarize . We annual statistics for NPI research days in field. If dates for NPI employees are omitted, expedition start and end dates will be used. Only staff paid by NPI should be registered, not collaborating partners. However, for cruises with Lance, data will be forwarded externally so it can be polite to include principal investigators by name.

**First name/Last name:** Register the name of the person.

**Organisation:** List the person's organisation. Organizations also have autocomplete, so be careful when typing to choose the correct organization if it is available. Avoid abbreviations.

**Country:** List the person's country.

**Roles:** Choose all the roles that apply for the person. Make sure to assign the role expedition/cruise leader to one person. 

**Expedition dates:** Register the arrival and departure date of the person. If left open, this will automatically be set to the expedition start and end date. If the person leaves f.ex. on a field trip and returns later, it should be registered twice - first arrival and departure date and last arrival and departure date. 

## Locations
Draw a bounding box on the map for the working areas. In addition, send the tracks to the Environmental Data Section by email. For fieldwork, the whole track is not needed, only locations such as camping sites and points where the research/other activity took place.   

[[https://github.com/npolar/npdc-expedition/blob/master/docs/img/Expedition_map_small.png | alt="Add boundary box in map"]]

**North:** Draw a bounding box on the map. North will be added automatically.

**East:** Draw a bounding box on the map. East will be added automatically.

**South:** Draw a bounding box on the map. South will be added automatically.

**West:** Draw a bounding box on the map. West will be added automatically.

**Placename:**  Add a placename. Note - a bounding box around f.ex. Ny-Ålesund, will not automatically tick Ny-Ålesund as location. In this case a placename should be added.

**Predefined area:** Choose a predefined area. For cruises, it is important to include the name of the sea as well. f.ex. work in Kongsfjorden, should include "Arctic Sea" as a predefined area - we need the sea names for the SeaDataNet collaboration (see [background](https://github.com/npolar/npdc-expedition/wiki/helpfile#background) above).

**Start date:**  Start date for the location stay.

**End date:** End date for the location stay.

Repeat the last fields for as many times a needed (use the blue +-button down to the right).


## File upload
Upload other files here such as images, logs etc.

The track should be sent to  [the Environmental Data Section](https://github.com/npolar/npdc-expedition/wiki/helpfile#contact)


## Edits
**Draft (not visible to Internet users):** When all the field are completed, change the draft to “no”. When set to "yes" the entry is not published (it will not be a part of the statistics nor visible on the web).

**Created, created by, updated, updated by:** These fields are updated automatically and only included to
show who added the entry in case you need to contact them if something is wrong f.ex.

**Comment for major registration updates:** Here you can should add big changes to an entry, f.ex. if you found out that more people than you first registered actually came and you had to alter the entry and thus also the statistics afterwards.

# Statistics
If dates are not filled in, statistics are estimated across all database entries. 

Statistics are counted per named person, so if there are no persons connected with the expedition, the expedition is not included in the statistics either. If persons are included but without dates, it is assumed that all persons join from expedition from start to end. If dates are included with the persons, these days are used to summarize the number of days in all estimations except locations, that have their own days.

# Contact
<a href="mailto:siri.uldal@npolar.no" onmouseover="this.href=this.href.replace(/x/g,'');">Siri Uldal</a> Environmental Data Section (technical)

<a href="mailto:christina.pedersen@npolar.no" onmouseover="this.href=this.href.replace(/x/g,'');">Christina A. Pedersen</a> Research Department (content issues)
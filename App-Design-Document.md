# Vāc - learn words effortlessly

## Objective

Vāc helps language learners who struggle with building vocabulary to effortlessly memorize new words they see during a day by using a dictionary, a one-click flashcard creator, and a learning algorithm that optimizes long-term memory retention.

## Audience

* The target audience of Vāc is language learners who specifically struggle with memorizing vocabulary. The foreign student market is the most immediate and most sizable target market of Vāc. A typical foreign student could encounter hundreds of new words every day, but there lacks an effective way for absorbing and learning the words. Foreign students are also a relatively affluent demographic group, most of which own an iPhone. But what really distinguishes this market is the enormity of their motivation to learn English, which means they would voluntarily download and frequently use Vāc without much external incitation.

* The secondary market for Vāc would be domestic students learning a second language in classroom setting, but it is difficult to retain users in this group. 

* There is also a massive hidden market: English learners in other countries. Just in China alone, there are hundreds of millions of people learning English, most of whom are considerably invested.

## Experience

## Technical

### External Services

* Dictionary API: HNKWordLookup CocoaPod
* UI API: GuillotineMenu
* UI API: DOFavoriteButton
* UI API: MDCSwipeToChoose

### Screens

* Introduction Page (on first-launch only) okayButton -> Dictionary Page
* Dictionary Page -> wordCell -> Individual Definition Page | -> menuButton -> Menu Page
* Individual Definition Page -> backButton -> Dictionary Page
* Menu Page -> dictionaryButton -> Dictionary Page | dashboardButton -> Dashboard Page | settingButton -> Setting Page
* Dashboard Page -> studyButton -> Flashcard Page | menuButton -> Menu Page
* Flashcard Page -> endButton -> Dashboard Page | menuButton -> Menu Page
* Setting Page -> menuButton -> Menu Page

### Classes/Data Model

**View/ViewController**

* DictionaryViewController
 * searchBar
 * wordCell
 * saveButton
 * menuButton
* MenuViewController
 * dictionaryPageButton
 * dashboardPageButton
 * flashcardPageButton
 * closeMenuButton
* DashboardViewController
 * menuButton
 * studyButton
 * statusView
* FlashcardViewController
 * menuButton
 * flashCard
* SettingViewController
 * menuButton
 * setting

**Function/Data Model**

* DictionaryDataSource
 * getDefinition
 * getPronunciation 
* Word
 * word
 * definition
 * pronunciation
 * dateAdded
 * dateLastStudied
 * dateNextStudy
 * intervalTillNextStudy 
* UserData
 * wordArray
 * numberWordsToStudy
 * nextStudySessionDate
* Flashcard
 * WordObject
 * numberRight
 * numberWrong
 * level
 * correctRatio
* IntervalCalc
 * easyFactor
 * calcInterval
* Reminder
 * remindToStudy

## MVP Milestones

**Week One**
- [x] design interface
- [x] prototype app
- [x] design algorithm
- [x] get feedbacks from target audience

**Week Two**
- [x] set up some basic UIs
- [x] integrate guillotine menu
- [x] perfect guillotine menu UI
- [x] integrate dictionary API

**Week Three**
- [x] implement API's getDefinition functions  
- [x] implement searchBar functionality
- [x] implement autocompletion
- [x] redesign algorithm to incorporate scales
- [x] implement individual word definition page
- [x] set up transitions between search and definition page
- [x] set up menu page segues
- [x] put new algorithm into code
- [x] user testing for dictionary

**Week Four**
- [x] set up flashcard views and data model
- [x] integrate flashcard flip animation
- [x] integrate flashcard tinder controls
- [x] implement flashcard algorithm
- [x] set up realm
- [x] implement realm for user data storage
- [x] implement dateNextStudy calculation
- [x] user testing for flashcard

**Week Five**
- [x] figure out what to do
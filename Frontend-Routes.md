## Frontend Routes
* ```Root```
  * ```App```
    * ```Modal```
    * ```TopNav```
    * (Component)
    * ```Footer```

Components to render between NavBar and Footer

* ```/```
  * ```Splash``` or ```Redirect to /latest```
* ```/latest```
  * ```Redirect to Splash``` or ```RecentIndex```
  * ```LeftNavBar```
* ```/create-set```
  * ```AuthModal``` or ```CreateSetForm```
  * ```CreateCardForm```
* ```/:username```
  * ```LeftNavBar```
  * ```SetIndexByDate```
  * ```SortAndFilter```
* `/:username/folders`
  * ```LeftNavBar```
  *`FoldersIndex`
* `/:username/folders/:foldername:/sets`
  * `LeftNavBar`
  * `SetsIndex`
* ```/sets/:setId/:setTitle```
  * ```LeftStudyNavBar```
  * ```ShowCard```
  * ```ForwardAndBackButton```
  * ```EditBar```
  * ```CardIndex```
* ```/sets/:setId/edit```
  * ```LeftNavBar```
  * ```SetIndexByDate```
  * ```SortAndFilter```
* ```/sets/:setId/learn```
  * ```Left Learn Nav```
  * ```Card```
  * ```Answer boxes```
* ```/sets/:setId/write```
  * ```LeftStatsTracker```
  * ```AnswerInputForm```

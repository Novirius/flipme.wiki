## Frontend Routes
* ```Root```
  * ```App```
    * ```TopNavBar```
    * (Component)
    * ```Footer```

Components to render between NavBar and Footer

* ```/```
  * ```Splash``` or ```Redirect to /latest```
* ```/latest```
  *```Redirect to Splash``` or ```RecentIndex```
  *```LeftNavBar```
* ```
1. /
   a. Splash
   b. Redirect latest(If logged in)
2. /latest
   a. Left Nav Bar
   b. Cards you own index list
3. /create-set
   a. sign up/in form (if logged out)
   b. Title component
   c. diagram component
   d. card form
   e. add card button
   f. create button
4. /:username
   a. Left Nav
   b. Card index by time since used
   c. Filter box
   d. Sort box
5. /:setId/:setTitle
   a. Left study Nav bar
   b. Card Component
   c. Left/Right button component
   d. Edit/Copy/Forward/Info component
6. /:setId/:setTitleFlashCards/
   a. Left study Nav bar
   b. Card Component
   c. Left/Right button component
   d. Edit/Copy/Forward/Info component
7. /:setId/:setTitleFlashCards/?new
   a. Form asking whether to share or not
8. /:setId/learn
   a. Left Learn Nav
   b. Card
   c. Answer boxes
9. /:setId/write
   a. Left write Tracker
   b. Card
   c. Answer input form
10. /:setId/edit
   a. sign up/in form (if logged out)
   b. Title component
   c. diagram component
   d. card form
   e. add card button
   f. create button
```

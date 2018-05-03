Hamburger menu on the left done according to the tutorial (https://habr.com/post/344474/).
Here are the main steps: 

1. Declare an array of pages in class Myapp in app.component.ts 
2. Initialise the array in the constructor
3. Import tabsPage at the top
4. Declare a menuClose/menuToggle button in app.html (https://ionicframework.com/docs/api/components/menu/MenuClose/). 
openPage(p) method is called when a user clicks on the menu, an element of the array(whatever was pressed) is send as a parameter 
5. Write the method openPage() in app.component.ts 
As parameters in navCtrl.setRoot we are sending the page page.component, and also page.index, which is the index that the user has chosen/pressed in menu. We need this parameter to know which of the 3 tabs needs to be opened.
6. Import navCtrl in app.component.ts (at the top)
7. Declare @ViewChild(Nav) navCtrl: Nav in class myApp
8. Declare a variable index in class TabsPage
9. Add "public navParams: NavParams" in parameters of the constructor 
10. In constructor: this.index = navParams.get('index'), to get the index
11. Whatever was received in previous point is send to tabs.html (<ion-tabs selectedIndex={{index}}>)
12 In order to see the hamburger menu in each tab add menu button in all pages postlist.html, categorylist.html, user-info.html

13 Adding a picture: save it to the folder: \src\assets\imgs\  and use in app.html (or any other page required)

![menu](https://github.com/makarenkoelena/Ionic-project/blob/master/wiki/4.png)
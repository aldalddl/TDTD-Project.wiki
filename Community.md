### Community part is a space where users share anxiety they have experienced and their own solutions that have overcome it.

* You can see posts written by others in each category by cause of anxiety, and you can also write your own posts. 

* You can also view other people's chatbot reports and your own chatbot reports.

* This is part of the collective intelligence function of our project.
<br/>

## Data management 
Data management works with Firebase linked to Android.
All posts of Community are stored in the **Firebase(Realtime Database)** in the following structure:

![파베구조](https://user-images.githubusercontent.com/47246760/114528437-fc271280-9c83-11eb-99ad-8faebd0b6e99.png)

    [Uses's UID] -
    [Cause of anxiety / Written date / Number of "Like" / User's UID / Written contents]
<br/>

## Usage

* Main Page - List of all posts
  
    (relevant to **community.java**)

    ![메인화면](https://user-images.githubusercontent.com/47246760/114526432-f16b7e00-9c81-11eb-8bcb-ee4f3176bc63.png)
#
<br/>

* Click **hamburger button in the upper left** -> 4 Post category (Family/Gender/Relationship/Ego)

    (relevant to **category_contents** folder)

    ![메뉴](https://user-images.githubusercontent.com/47246760/114526435-f2041480-9c81-11eb-9263-12e5743d2578.png)

    If select one of them, can see posts belonging to that category.
#
<br/>


* Click **image button in the upper right** -> To see my reports or write posts

    (relevant to **reportFragment.java**)

    ![보고서버튼클릭](https://user-images.githubusercontent.com/47246760/114526634-24ae0d00-9c82-11eb-8c6f-a4fae062d45e.png)

    Here are the Todack chatbot reports you received.
#
<br/>


* Click one of the reports -> Can see detailed analysis of reports

    (relevant to **report** folder)

    ![보고서기록클릭](https://user-images.githubusercontent.com/47246760/114526626-224bb300-9c82-11eb-8ba8-8d1b5b9797a0.png)
#
<br/>


* Click **'내 이야기 들려주기'button** -> To write my own solution about that psychological problem

    (relevant to **writingSolution.java** in the **report** folder)

    ![보고서작성](https://user-images.githubusercontent.com/47246760/114526643-25df3a00-9c82-11eb-8864-2154d93089f9.png)
#
<br/>


* Back on the main page, click on one of the posts -> Can see detailed of the post / Can press "Like" / Can see the writer's report.

    (relevant to **community_detail.java**)

    ![글자세히보기](https://user-images.githubusercontent.com/47246760/114526657-28419400-9c82-11eb-82c4-318b2e9a565f.png)

    If click **'레포트 보러가기'button**, can see the writer's report.


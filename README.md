
 
  <style>
  .box3 {
            width: 200px;
            height: 20px;
             </style>

   <style>
  h4 {
            text-shadow: 2px 2px 5px gray;
        }
 </style>
 

 
 
 
 <style>
  .box6 {
            width: 110px;
            height: 170px;
           background: conic-gradient(lightcoral,lightgrey, lightgreen, lightblue);
   animation: bounce 2s 8;
        }
        @keyframes bounce {
            8%, 100% { transform: translateY(5); }
            50% { transform: translateY(-80px); }
        }
 </style>

 
 
 
 
  <style>
  .box1 {
            width: 200px;
            height: 200px;
            background: conic-gradient(red, lightyellow, green, lightblue);
            border-radius: 50%;
        }
 </style>
 
  

 
  
 
 <!DOCTYPE html>
<html lang="en">

  <meta charset="UTF-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0">
 <title>CSS Modal Windows</title>
 <style>
  .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
        }
        .modal-content {
            background: white;
            padding: 20px;
            margin: 15% auto;
            width: 50%;
        }
 </style>





 
 
 



















<style type="text/css">
    .card {
      box-shadow: 0 5px 10px 0 rgba(0, 0, 0, 0.3), 0 7px 21px 0 rgba(0, 0, 0, 0.20);
      width: 250px;
      font-family: sans-serif;
      color: #f8f9f9;
    }
    .card-header {
      padding: 10px;
      font-size: 18px;
      background:#7cb34f ;
    }
    .card-body {
      padding: 10px;
      background:#2d4caf50 ;
    }
  </style>

 
  <title>Play It Yourself</title>
  <style type="text/css">
        @keyframes myAnimation {
      fr om {
        background-color: gold;
        left: 0px;
      }
      to {
        background-color: green;
        left: 200px;
      }
    }
        
    .div1350 {
      animation-name: myAnimation;
      animation-duration: 2s;
      animation-iteration-count: infinite;
      animation-direction: normal;
      position: relative;
      width: 100px;
      height: 100px;
    }
  </style>




   <style>
  .div1250{
   animation: animation_name 5s infinite;
  }
  
  @-webkit-keyframes animation_name {
   from {
    padding: 0%;
    ;
   }
   to {
    padding: 40%;
   }
  }
  
  @keyframes animation_name {
   from {
    padding: 0%;
   }
   to {
    padding: 40%;
   }
  }
 </style>


 <style>
  .div1150{
            width: 100px;
            height: 20px;
            background-color:grayscale;
            animation: move 2s infinite alternate;
        }
        @keyframes move {
            from { transform: translateX(0); }
            to { transform: translateX(200px); }
        }
 </style>



 
 
 
 <style type="text/css">
    p {
      text-shadow: 2px 2px;
    }
  </style>

 
  <style type="text/css">
    @keyframes myAnimation {
      0 % {
        background-color: gold;
        top: 0px;
        left: 0px;
      }
      25% {
        background-color: green;
        top: 100px;
        left: 100px;
      }
      50% {
        background-color: gold;
        top: 0px;
        left: 100px;
      }
      75% {
        background-color: green;
        top: 100px;
        left: 0px;
      }
      100% {
        background-color: gold;
        top: 0px;
        right: 0px;
      }
    }
    
    .div1050 {
      animation-name: myAnimation;
      animation-duration: 2s;
      /* try to change the value below with a number */
      animation-iteration-count: infinite;
      position: relative;
      width: 50px;
      height: 50px;
      background-color: gold;
    }
  </style>




 <style type="text/css">
    .div750 {
      width: 100px;
      height: 100px;
      background:teal;
      transition-property: width, height, background;
      transition-duration: 2s;
    }
    .div750:hover {
      width: 200px;
      height: 200px;
      background:t;
    }
  </style>

  <style type="text/css">
    .div350 {
      overflow-y: scroll;
      width: 150px;
      height: 170px;
     background-image: radial-gradient(circle at 0% 30%, red, yellow, green);
           border: px solid black;
    }
  </style>

 <script type="text/javascript" src="fr/paper-0.12.18.js"></script>
 <script type="text/javascript">
  paper.install(window);
  
  window.onload = function() {
   paper.setup('myCanvas');
  
   var decahedron = new Path.RegularPolygon(new Point(200, 70), 10, 50);
   decahedron.fillColor = 'green';
  
   view.draw();
  };
 </script>







<style>
  @-webkit-keyframes example {
   from {
    top: -100px;
    opacity: 0;
   }
   to {
    top: 0px;
    opacity: 1;
   }
  }
  /* Add animation (Standard syntax) */
  
  @keyframes example {
   from {
    top: -100px;
    opacity: 0;
   }
   to {
    top: 0px;
    opacity: 1;
   }
  }
  /* The modal's background */
  
  .modal {
   display: none;
   position: fixed;
   left: 0;
   top: 0;
   width: 100%;
   height: 100%;
   overflow: auto;
   background-color: rgb(0, 0, 0);
   background-color: rgba(0, 0, 0, 0.4);
  }
  /* Display the modal when targeted */
  
  .modal:target {
   display: table;
   position: absolute;
  }
  /* The modal box */
  
  .modal-dialog {
   display: table-cell;
   vertical-align: middle;
  }
  /* The modal's content */
  
  .modal-dialog .modal-content {
   margin: auto;
   background-color: #f3f3f3;
   position: relative;
   padding: 0;
   outline: 0;
   border: 1px #777 solid;
   text-align: justify;
   width: 80%;
   box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2), 0 6px 20px 0 rgba(0, 0, 0, 0.19);
   /* Add animation */
   -webkit-animation-name: example;
   /* Chrome, Safari, Opera */
   -webkit-animation-duration: 0.5s;
   /* Chrome, Safari, Opera */
   animation-name: example;
   animation-duration: 0.5s;
  }
  /* The button used to close the modal */
  
  .closebtn {
   text-decoration: none;
   float: right;
   font-size: 35px;
   font-weight: bold;
   color: #fff;
  }
  
  .closebtn:hover,
  .closebtn:focus {
   color: #000;
   text-decoration: none;
   cursor: pointer;
  }
  
  .container {
   padding: 2px 16px;
  }
  
  header {
   background-color: #5cb85c;
   font-size: 25px;
   color: white;
  }
  
  footer {
   background-color: #5cb85c;
   font-size: 20px;
   color: white;
  }
 </style>


  <style>
 .div50 {
   border: px solid ;
   margin-op: 0px;
   paddig: 0px;
  }
  
  .topleft {
   border-top-left-radius:30px;
 Background:green;
Height:300;
Width:460;
  }
  
  .topright {
   border-top-right-radius: 30px;
  Background:#173459 ;
Height:380;
Width:460;

}
  
  .topright1 {
   border-top-right-radius:50px;
 Background:;
Height:;
Width:;
}
  .bottomleft {
   border-bottom-left-radius:30px;
 Background:;
Height:300;
Width:460;
  }
  
  .bottomright {
   border-bottom-right-radius:30px;
 Background:;
Height:300;
Width:460;
  }
   .bottomleft1 {
   border-bottom-left-radius:50px;
 Background:;
Height:;
Width:;
  }

  .all {
   border-radius: 25px;
  }
 </style>



 

<style type="text/css">
    img {
      border-radius: 10px;
Height:60;
Width:40;
    }
  </style>
 
     
   <style>
  .fxd_cls {
   position: fixed;
 background-image: linear-gradient
  (rgba(0, 255, 0, 0.0), rgba(0, 255, 0, 1.0));
  Color:;
 
  }
 </style>

  <meta name="viewport" content="width=device-width, initial-scale=1">

 <style>
  @-webkit-keyframes example {
   from {
    top: -100px;
    opacity: 0;
   }
   to {
    top: 0px;
    opacity: 1;
   }
  }
  /* Add animation (Standard syntax) */
  
  @keyframes example {
   from {
    top: -100px;
    opacity: 0;
   }
   to {
    top: 0px;
    opacity: 1;
   }
  }
  /* The modal's background */
  
  .modal {
   display: none;
   position: fixed;
   left: 0;
   top: 0;
   width: 100%;
   height: 100%;
   overflow: auto;
   background-color: rgb(0, 0, 0);
   background-color: rgba(0, 0, 0, 0.4);
  }
  /* Display the modal when targeted */
  
  .modal:target {
   display: table;
   position: absolute;
  }
  /* The modal box */
  
  .modal-dialog {
   display: table-cell;
   vertical-align: middle;
  }
  /* The modal's content */
  
  .modal-dialog .modal-content {
   margin: auto;
   background-color: #f3f3f3;
   position: relative;
   padding: 0;
   outline: 0;
   border: 1px #777 solid;
   text-align: justify;
   width: 80%;
   box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2), 0 6px 20px 0 rgba(0, 0, 0, 0.19);
   /* Add animation */
   -webkit-animation-name: example;
   /* Chrome, Safari, Opera */
   -webkit-animation-duration: 0.5s;
   /* Chrome, Safari, Opera */
   animation-name: example;
   animation-duration: 0.5s;
  }
  /* The button used to close the modal */
  
  .closebtn {
   text-decoration: none;
   float: right;
   font-size: 35px;
   font-weight: bold;
   color: #fff;
  }
  
  .closebtn:hover,
  .closebtn:focus {
   color: #000;
   text-decoration: none;
   cursor: pointer;
  }
  
  .container {
   padding: 2px 16px;
  }
  
  header {
   background-color: #5cb85c;
   font-size: 25px;
   color: white;
  }
  
  footer {
   background-color: #5cb85c;
   font-size: 20px;
   color: white;
  }
 </style>





  <style type="text/css">
    * {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      background-color:;
    }
    .image-container1 {
      margin: 0 auto; /*center  the image containers */
      width:100%;
      box-shadow : 0 15px 30px
       
        rgba(0,0,0,0.30), 0 11px 8px rgba(0,0,0,0.22); /* material box shadow red*/
   
            margin-bottom: 0px;
      transition-duration: 1s;
    }
    .image-container:hover {
      width: 100%;
      background-color:red;


      box-shadow: 0 18px 36px rgba(0,0,0,0.30), 0 14px 11px rgba(0,0,0,0.22);
    }
    /* make the images responsive */
    img {
      width: 100%;
      height:70;
      background-color:red;

    }
    .image-description {
      padding: 0 15px 15px 15px;
      text-align: center;
    }
    
    /* lightbox stylesheet */
    .lightbox {
      display: table; /* helps us center the lightbox-content */
      transition-duration: 1s; /* duration of the fade in effect */
    
      /* make the lightbox occupy the entire page */
      position: fixed;
      top: -100%; /* hide the lightbox above the top edge */
      left: 0;
      width: 100%;
      height: 100%;
      background-color:red;

      background: rgba(0, 0, 0, 0.7); /* black with 0.7 opacity */
    }
    .lightbox:target {
      top: 0; /* make the lightbox cover the entire page */
    }
 
     .lightbox-content {
      display: table-cell;
      vertical-align: middle; /* vertically center */
      text-align: center; /* horizontally center */
    }
    .close {
      /* position the CLOSE button to the top-right corner */
      position: absolute;
      top: 10px;
      right: 10px;
    background-color:red;

      /* style the close button */
      font-size: 20px;
      font-weight: 300;
      text-decoration: none;
      background-color:red;


    }
    
    /* make the image responsive */
    .lightbox img {
      max-width: 100%;
      height: auto;
      background-color:red;

    }
  </Style>
   


   <script type="text/javascript" src="fr/paper.js"></script>
 <script type="text/javascript">
  paper.install(window);

  window.onload = function()
  {

   paper.setup('myCanvas');
   var triangle = new Path.RegularPolygon(new Point(80, 70), 3, 50);
   triangle.fillColor = 'red';

   view.draw();

  }
 </script>

 


 <style>
  #anim {
   animation: animation_name 1s infinite;
  }
  
  @-webkit-keyframes animation_name {
   from {
    border: 1px solid green;
   }
   to {
    border: 10px dotted red;
   }
  }
  
  @keyframes animation_name {
   from {
    box-shadow: 0px 0px 0px #888888;
   }
   to {
    box-shadow: 10px 10px 5px #888888;
   }
  }
 </style>


  <style type="text/css">
    * {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
    }
    .nav-bar a {
      text-decoration: none;
      color: black;
      display: block;
    }
    .nav-bar > ul {
      list-style-type: none;
      margin: 0;
      padding: 0;
    }
    .nav-bar > ul > li > a {
      padding: 10px;
      background:lightgrey;
     color:purple;
    }
    .nav-bar > ul > li > a:hover {
      background: #173459;
      color:;
    }
    .nav-bar .active {
      background:#173459 ;
      color:grey;
    }
    .nav-bar li {
      float: left;
      width: 25%; /* 100% / 4 (number of li elements) = 25% */
      text-align: center;
      border-right: 1px solid purple; /* for the borders */
    }
    .nav-bar li:last-child {
      border: none;
    }
  </style>

  <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons" />
  <style type="text/css">
    * {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
     
      Background:;
    }
    .form-container {
      margin: 20px;
      padding: 15px;
      background: #173459;
      color: black;
      box-shadow: 0 5px 10px 0 rgba(0, 0, 0, 0.3), 0 7px 21px 0 rgba(0, 0, 0, 0.20);
    }
    .input-cnt {
      display: flex; /* display the icon and the input in a line */
      margin-bottom: 15px;
    }
    .input-cnt:last-child {
      margin-bottom: 0px;
    }
    .input-cnt > i {
      min-width: 40px; /* set a minimum width for the icon */
      padding: 10px; /* make sure the icon is centered vertically */
      tex-align: center; /* horizontally center the icon */
      background: grey;
      border-top-left-radius: 20px;
      border-bottom-left-radius: 20px;
      color: blue;
    }
    /* change styles when focused */
    .input-cnt:hover > i {
      background: #0076ff;
      color:grey;
    }
    /* style the inputs */
    .input-cnt > input[type="text"], .input-cnt > input[type="password"] {
      outline: none;
      border: none;
      padding: 10px;
      border: 1px solid lightgrey;
      border-top-right-radius: 20px;
      border-top-left-radius: 0px;
      border-bottom-right-radius: 20px;
      border-bottom-left-radius: 0px;
      width: 100%;
    }
    /* style the submit button */
    .input-cnt > input[type="submit"] {
      border: none;
      border-radius: 20px;
      outline: none;
      width: 75%;
      margin: 0 auto;
      font-size: 105%;
      padding: 8px;
      color: #0076ff;
      background:blue;
      transition-duration: .5s;
    }
    /* add a hover effect for the submit button */
    .input-cnt > input[type="submit"]:hover {
      color:purple;
      background: #0076f;
    }
  </style>

    <style>
 .div43 {
  color: white;
  font-size: 35px;
  width: 30px;
  height: 30px;
  border: 10px double black;
  padding: 20px;
  background: url("images/noisy-blue.jpg");
  background-clip: padding-box;
  -webkit-background-clip: padding-box;
}

 </style>

   <style type="text/css">
    .div42 {
      background-image: radial-gradient(circle at 0% 30%, red, yellow, green);
      width: 350px;
      height: 200px;
    }
  </style>
<style type="text/css">
  @keyframes myAnimation {
  from {🫨
    font-size: 15px;
    color: blue;
  }
  to {
    font-size: 40px;
    color: red;
  }
}
    
.div44 {
  animation-name: myAnimation;
  animation-duration:1s;
  animation-fill-mode: none;
}
  @keyframes myAnimation {
  from {
    font-size:5px;
    color:blue;
  }
  to {
    font-size:80px;
    color:red;
  }
}
    
.div44{
  animation-name: myAnimation;
  animation-duration: 2s;
  animation-fill-mode: none;
}
 
 
   </style>
 



<style type="text/css">
    .div41 {
  background-image: repeating-radial-gradient(green 20%, grey 10%,lightcoral   40%);                 
  
      width: 350px; 
      height: 280px;    
    }
  </style>


 <style>
  span {
   display: none;
  }
  
   :target {
   display: block;
  }
 </style>

  <style>
  #anbody {
   animation: animation_name 5s infinite;
  }
  
  @-webkit-keyframes animation_name {
   from {
    padding: 0%;
    ;
   }
   to {
    padding: 70%;
   }
  }
  
  @keyframes animation_name {
   from {
    /padding: 0%;
   }
   to {
    padding: 40%;
   }
  }
 </style>


 


   
 
    
 <title> Try It Yourself </title>
  <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons" />
  <style type="text/css">
    * {
      box-sizing: border-box;
    }
    .input-cnt {
      display: flex;
    }
    .input-cnt > i {
      min-width: 40px;
      padding: 10px;
      text-align: center;
      background:grey;
      border-top-left-radius: 20px;
      border-bottom-left-radius: 20px;
    }
    .input-cnt > input {
      outline: none;
      border: none;
      padding: 10px;
      border: 1px solid purple;
      border-top-right-radius: 20px;
      border-top-left-radius: 0px;
      border-bottom-right-radius: 20px;
      border-bottom-left-radius: 0px;
      width: 60%;
      transition: width .5s;
    }
    .input-cnt:hover > input {
      border: 2px solid #0076ff;
      width: 100%;
    }
    .input-cnt:hover > i {
      background: #0076ff;
      color: whit;
    }
  </style>

 <style>
  #footer {
   position: fixed;
   left:280px;
   bottom:90px;
   height:20px;
   width: 20%;
   
  }
 </style>
  <style type="text/css">
    .div102 {
      background:grey;
     width: 210px;
    height: 55px;
     color:black;
   }
  </style>
    <style type="text/css">
    .div103 {
      background:#333111;
     width: 360px;
    height: 30px;
     color:white;
   }
  </style>
  <style type="text/css">
    .div104 {
      background:#333111;
     width: 360px;
    height: 300px;
     color:white;
   }
  </style>

  <style type="text/css">
    .div105 {
      background:#333111;
     width: 360px;
    height: 380px;
     color:white;
   }
  </style>

  <style type="text/css">
    .div106 {
      background:#333111 ;
     width: 360px;
    height: 30px;
     color:white;
   }
  </style>
  <style type="text/css">
    .div107 {
      background:#333111;
     width: 360px;
    height: 380px;
     color:white;
   }
  </style>


  
<meta name="viewport" content="width=device-width, initial-scale=1.0">
 <title>CSS Transition Duration</title>
 <style>
  . {
            width: 100px;
            height: 100px;
            background-color: lightcoral;
            transition: transform 2s;
        }
        .box:hover {
            transform: scale(1.5);
        }
 </style>

  <style type="text/css">
    img {
      border-radius: 50%;
    }
  </style>

  

  <style type="text/css">
    .div450 {
      color: white;
      font-size: 35px;
      width: 200px;
      height: 170px;
      border: 10px double black;
      padding: 20px;
     
     background: url("fr/img2.webp");
      background-clip: border-box;
      -webkit-background-clip: border-box;
    }
  </style>

 <style>
  .clsani {
   transform: rotateZ(50deg)
  }
  
  .clsbox {
   width: 140px;
   height: 160px;
   background:light;
  }
 </style>
 
  <style type="text/css">
    @keyframes myAnimation {
      from {
        font-size: 15px;
        color: blue;
      }
      to {
        font-size: 40px;
        color: red;
      }
    }
        
    .p1 {
      animation-name: myAnimation;
      animation-duration: 2s;
      animation-fill-mode: none;
    }
  </style>


  <style type="text/css">
   .div20 {
      background-image: linear-gradient(pink,orange);
      /* same as background-image: linear-gradient(to bottom,#173459,red); */
      width: 300px;
      height: 170px;
    }
  </style>
  
  
    <style type="text/css">
    .div21 {
      
            width: 300px;
      height: 300px;
     Background:purple;
      
    }
  </style>

  

  
 <style type="text/css">
   .div22{
      background-image: linear-gradient(to bottom right,red,#903C56);
      width: 300px;
      height: 300px;
    }
  </style>
  
  
 <style type="text/css">
    .div23 {
      background-image: linear-gradient(to right,#903C56
,lightgrey);
      width: 335px;
      height: 240px;
    }
  </style>
  
  
 <style type="text/css">
   .div24{
      background-image: linear-gradient(to bottom right,lightblue, #173459 );
      width: 332px;
      height: 147px;
      margin:5;
    }
  </style>


<style type="text/css">
    .div00 {
      overflow-x: scroll;
      width: 360px;
      height: 130px;
      background:lightgrey;
    }
  </style>

<style type="text/css">
    .div000 {
      overflow-x: scroll;
      width: 360px;
      height: 260px;
      background:lightgrey;
    }
  </style>

  
  <title>Play It Yourself</title>
  <style type="text/css">
    .div4 {
      overflow-x: scroll;
      width: 360px;
      height: 240px;
      background:lightgrey;
    }
  </style>
 <style type="text/css">
    .div5 {
      overflow-x: scroll;
      width: 360px;
      height: 200px;
 background:;
    }
          }
  </style>
 <style type="text/css">
    .div6 {
    overflow-x: scroll;
      width: 360px;
      height: 130px;
   
     }
          }
  </style>

 <style type="text/css">
    .div7 {
      overflow-x: scroll;
      width: 360px;
      height: 140px;
 Background:#808000;  }
          
  </style>



  <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons" />
  
  
 <style type="text/css">
    .div1 {
      border-radius: 10px;
      width: 280px;
      height: 170px;
      padding: 10px;
      color: #f8f9f;
      background: ;
    }
  </style>
  <style type="text/css">
    .div2 {
      border-radius: 20px;
      width: 60px;
      height: 60px;
      padding: 10px;
      color: #f8f9f9;
      background:lightblue  20px;
    }
  </style>
 <style type="text/css">
    .div05{
      border-radius: 20px;
      width: 60px;
      height: 60px;
      padding: 10px;
      color: #f8f9f9;
      background:purple
      ;
    }
  </style>


 <style type="text/css">
    .div3 {
     
      width: 80px;
      height: 80px;
      padding: 10px;
     
      background:#c0c0c0;
    }
  </style>





 <style type="text/css">
    .div02 {
      border-radius: 50px;
      width: 70px;
      height: 60px;
      color:red;
      background:lightgrey;
    }
  </style>
  <style type="text/css">
    .div03{
      border-radius:100px;
      width:70px;
      height:70px;
     color:white;   
      background:lightgreen;
   
    }
  </style>
 <style type="text/css">
    .div04{
      border-radius: 50px;
      width:80px;
      height:80px;
     color:white;   
      background:#78969D;
   
    }
  </style>

<style type="text/css">
    .div06 {
      border-radius: 50px;
      width: 40px;
      height: 40px;
      padding: 10px;
      color: white;
      background:#008080;
    }
  </style>
 <style type="text/css">
    .div07 {
       width: 60px;
      height: 60px;
      padding: 10px;
      color:purple;
      background:#808000;
    }
  </style>
 
 <style type="text/css">
    .div08{
      background:grey;
       width:60px;
   
        }
  </style>
 
 <style type="text/css">
    .div09 {
         background:#333111;
    }
  </style>
 



  </head>

<body background=


>
 
  

  <div class="">
 <div class="fxd_cls">
 <div class="div div6 bottomright bottomleft topleft topright"><table><tr><th>
  <div class="input-cnt">  <i class="material-icons">search</i>
 <input type="text" placeholder="Search here.. choiseas interior." /> </div>
</Th><th>
  <div class="div06">
 <a href="https://docs.google.com/document/d/1O9eCVBzVbAVU8QUtFUmY9XhVY2TghF_FU7VMTAv_R20/edit?usp=drivesdk " target="_blank">
<img src="/storage/emulated/0/DCIM/Screenshots/IMG_20250223_22291
8.jpg" /></a></div>
</Th><th>
  <div class="div06">
 <a href="https://docs.google.com/document/d/1O9eCVBzVbAVU8QUtFUmY9XhVY2TghF_FU7VMTAv_R20/edit?usp=drivesdk " target="_blank">
<img src="/storage/emulated/0/
DCIM/Screenshots/IMG_20250223_222346.jpg" /></a></div>
</Th><th>
  <div class="div06"><big><img src="/storage/emulated/0/
WhatsApp/Media/WhatsApp Images/IMG_20250224_024524.jpg"width="110"heighte="50"/>
</Div>
</Th>

</Tr></table><hr>

 <div class="nav-bar">
 <ul><smaal>
 <li><a href="#tar1"class="actie">
 <font color="white"><i class="material-icons">
 article</i><br>article </A></font> </Li>

   <li><a href="#tar2"class="actie">
 <font color="white">
 <i class="material-icons">
 face</i><br>joining</A></font> </Li>

    <li><a href="#tar3"class="actie">
 <font color="white">
 <i class="material-icons">
 map-</i><br>loceson</A> </font></Li>
 
 <li><a href="#tar10"class="acticl">
  <font color="white">
  <i class="material-icons">person
  </i>
 <br>may.ad</A> </font></Li>


</ul>
  </div></div></div>

   <div id="footer"><center>
 <Div class="div03">
 <Center> <a href="#tar5"class=""><font color="white"><strong>
   <li><a href="#tar5"class="acticl">
  <i class="material-icons">home</i><Br>home</Font></Strong>
</A></Center>

</Div></Div>










 <Span id="tar1">
 
 <Br><Br><Br><Br><Br><Br>
 
  <link rel="stylesheet" href="fr/bootstrap-5.3.3.css">
 <style>
  .progress-bar { position: fixed; top:130; left: 0; height: 5px; background: blue; width: 0%; }
 </style>
 <script>
  window.onscroll = function() {
                let scrollPercent = (window.scrollY / (document.documentElement.scrollHeight - window.innerHeight)) * 100;
                document.querySelector(".progress-bar").style.width = scrollPercent + "%";
            };
 </script>



,<div class="progress-bar fxd_cls"></div>
 <div style=" height: 2000px;">

  
  
  
  
  
  
   <div class="div5">
<Table><Tr>
<Th> 
   <div class="div350 box3 div50 topright1 bottomleft1">   
<div class="div05 div1250 ">
   ss  
<font color="lighteblue"><h4>
hay.welcome.to.<br>may.sayid
.choiseas.interior. <br>online.platform<br>lanch.bay.<br>saddam.raayin</h4>
</font>
   </div> 
   </div> 
  </Th>
  
  
  
   <Th>
  <div class="box6 div44 div "> 
 <font Color=" ">
 popforsiling
 penting
 valpepar
 electrisiyan
 rcc. pcc
 tayil.floring
 palis. wood
 pvc. paynel
 slayding.dor</font></div>
  </Th>
 
 
 
 
 
  
  <th>
 <Table><Tr class="div1150"> <br> 
 

 <Th>
  <div class="div1  div41 box3  "> 
   <div class="  div44 p1"> <br><br><br>choiseas.interior</div>
    </div>
 </Th>
 
 
<Th>
  <div class=" div1 div42 "> 
   <hr> </div>

 </Th>
 <Th>
  <div class="div1 box1 "> <hr>
  </div>
 </Th>
<Th>
  <div class=" div1 div22"> <hr>
  </div>
 </Th>
 <Th>
 <div class=" div1 div20"> <hr></div>
 </Th>
 <Th>
  <div class=" div1 div21"> <hr>
  </div>
 </Th><Th>
 <div class="div1 div20 "> <hr></div>
 </Th><Th>
  <div class=" div1 div22"> <hr></div>
 </Th><Th></div> 
</Tr></Table>
 </Th>  
</tr></table> 
</Div>  <br> 


<div class="div106 div50 topright1
topleft1  bottomright1">
<div class=" div1150">
choiseas.video.ad
</Div></Div> 

 <div class="div7"> 
 
<Table><tr class=""><br>
<th><div class="gallery div550 ">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/VidMate/download/35👌Top_False_Ceiling_Design___Bedroom_Ceiling_Ideas_2024___Bedroom_Ceiling_Models_Photo_Pop_Ceiling(144p).mp4
"> </video>
  <font class="black">pop.walpaning
  </font>

</Div></a></Th> 
 <th><div class="gallery">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/WhatsApp/Media/Whats
App Video/VID-20250212-WA0003.mp4"> </video>
<p class="image-description">pop.walpaning </p> 
</Div></a></Th> 
 <th><div class="gallery">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/WhatsApp/Media/Whats
App Video/VID-20250212-WA0003.mp4"> </video>
<p class="image-description">pop.walpaning </p> 
</Div></a></Th> 
 <th><div class="gallery">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/VidMate/download/35👌Top_False_Ceiling_Design___Bedroom_Ceiling_Ideas_2024___Bedroom_Ceiling_Models_Photo_Pop_Ceiling(144p).mp4
"> </video>
<p class="image-description">pop.walpaning </p> 
</Div></a></Th> 
 <th><div class="gallery">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/WhatsApp/Media/Whats
App Video/VID-20250212-WA0003.mp4"> </video>
<p class="image-description">pop.walpaning </p> 
</Div></a></Th> 
 <th><div class="gallery">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/WhatsApp/Media/Whats
App Video/VID-20250212-WA0003.mp4"> </video>
<p class="image-description">pop.walpaning </p> 
</Div></a></Th> 
 <th><div class="gallery">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/WhatsApp/Media/Whats
App Video/VID-20250212-WA0003.mp4"> </video>
<p class="image-description">pop.walpaning </p> 
</Div></a></Th> 
 <th><div class="gallery">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/WhatsApp/Media/Whats
App Video/VID-20250212-WA0003.mp4"> </video>
<p class="image-description">pop.walpaning </p> 
</Div></a></Th> 
 <th><div class="gallery">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/WhatsApp/Media/Whats
App Video/VID-20250212-WA0003.mp4"> </video>
<p class="image-description">pop.walpaning </p> 
</Div></a></Th> 
 <th><div class="gallery">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/WhatsApp/Media/Whats
App Video/VID-20250212-WA0003.mp4"> </video>
<p class="image-description">pop.walpaning </p> 
</Div></a></Th> 
 <th><div class="gallery">
    <div class="image-container1" id="container1"> 
 <a href="#image1">
<!--Starts with no sound--><video width="120"height="80"muted="true" controls autoplay=
"true" src="/storage/emulated/0/WhatsApp/Media/Whats
App Video/VID-20250212-WA0003.mp4"> </video>
<p class="image-description">pop.walpaning </p> 

</Div></a></Th> 
</Tr></table>
  <div class="lightbox" id="image1">
    <a href="#" class="close">CLOSE</a>  <div class="lightbox-content">
    <!--Starts with no sound-->
 <video width="120" muted="true" controls autoplay="true" src="
 /storage/emulated/0/VidMate/download/Ceiling_Pop_Light_Design_ceiling_light_without_false_ceiling_pop_ceiling_2022(360p).mp4">
  </video>
 </div> </div></div> <br>   
    
    
    
  <div class="div106 topleft ">
<div class="div1150">
choiseas.foto.ad
</Div></Div>
  
<div class="div00"><br> 
 <table><tr>
 <th>
<div class="div750">ffcf</div> 
 </th>
  <th>
<div class="div750">ffcf</div> 
 </th>
 <th>
<div class="div750">ffcf</div> 
 </th>
  <th>
<div class="div750">ffcf</div> 
 </th><th>
<div class="div750">ffcf</div> 
 </th>
  <th>
<div class="div750">ffcf</div> 
 </th></tr></table>
</div>
<br>






<div class="div106">
<div class="div1150">
choiseas.contekter.ad
</Div></Div>
<br>
 <div class="div4"> 
<Table><tr>
<Th>
  <buttononclick="document. getElementById('modal').style.
  display='block'">
 <div class=" div2"> open
  <div id="modal" class="modal">
  <div class="modal-content">
   <p>Modal Content</p>
   <button onclick="document.getElementById('modal').style.display='none'">Close</button>
  </div>
 </div>
 </div>
 </button>
 
</Th><th>
All<br>type<br>penting 
 </Th><Th>
 <div class="div2"> 
 <div class="media">
  <div class="media-left">
   <a href="#"><img src="
/storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg
" /></a>
  </div></div></div>
</Th><th>
All<br>type<br>carpenter 
 </Th>
 <Th>
 <div class="div2"> 
 <div class="media">
  <div class="media-left">
  <a href="#"><img src="/storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg" /></a>
  </div></div></div>
</Th><th>
All<br>type<br>slayding
 </Th>
<Th>
 <div class="div2"> 
 <div class="media">
  <div class="media-left">
 <a href="#"><img src="/storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg
" /></a>
  </div></div></div>
   </Th><th>
All<br>type<br>electrisiyan 
 </Th>
 <Th>
</Tr></table>
 <Table><tr>
<Th>
 <div class=" div2"> 
 <div class="media">
  <div class="media-left">
  <a href="#"><img src="
 /storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg
" /></a>
 </div></div></div>
</Th><th>
All<br>type<br>penting 
 </Th><Th>
 <div class="div2"> 
 <div class="media">
  <div class="media-left">
   <a href="#"><img src="
/storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg
" /></a>
  </div></div></div>
</Th><th>
All<br>type<br>carpenter 
 </Th>
 <Th>
 <div class="div2"> 
 <div class="media">
  <div class="media-left">
  <a href="#"><img src="/storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg" /></a>
  </div></div></div>
</Th><th>
All<br>type<br>slayding
 </Th>
<Th>
 <div class="div2"> 
 <div class="media">
  <div class="media-left">
 <a href="#"><img src="/storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg
" /></a>
  </div></div></div>
   </Th><th>
All<br>type<br>electrisiyan 
 </Th>
 <Th>
</Tr></table>
 <Table><tr>
<Th>
 <div class=" div2"> 
 <div class="media">
  <div class="media-left">
  <a href="#"><img src="
 /storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg
" /></a>
 </div></div></div>
</Th><th>
All<br>type<br>penting 
 </Th><Th>
 <div class="div2"> 
 <div class="media">
  <div class="media-left">
   <a href="#"><img src="
/storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg
" /></a>
  </div></div></div>
</Th><th>
All<br>type<br>carpenter 
 </Th>
 <Th>
 <div class="div2"> 
 <div class="media">
  <div class="media-left">
  <a href="#"><img src="/storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg" /></a>
  </div></div></div>
</Th><th>
All<br>type<br>slayding
 </Th>
<Th>
 <div class="div2"> 
 <div class="media">
  <div class="media-left">
 <a href="#"><img src="/storage/emulated/0/DCIM/Screenshots/IMG_20241218_002521.jpg
" /></a>
  </div></div></div>
   </Th><th>
All<br>type<br>electrisiyan 
 </Th>
 <Th>
</Tr></table>
 </div>
 <br>
 
 
<div class="div106">
<div class="div1150">
choiseas.cuvalety.ad
</Div></Div>

 <div class="div000"> <br>
 <table><tr>
<Th>
 <div class="card">
    <div class="card-header">
      Lorem Ipsum
    </div>
    <div class="card-body">
      Maecenas dictum metus in leo aliquam, nec pellentesque mauris vulputate. Phasellus dui eros, efficitur et turpis a, lacinia sollicitudin lectus. In hac habitasse platea dictumst. Sed dictum augue lectus, sit amet condimentum mauris maximus nec.
    </div>
  </div>
</Th>
<Th>
 <div class="card">
    <div class="card-header">
      Lorem Ipsum
    </div>
    <div class="card-body">
      Maecenas dictum metus in leo aliquam, nec pellentesque mauris vulputate. Phasellus dui eros, efficitur et turpis a, lacinia sollicitudin lectus. In hac habitasse platea dictumst. Sed dictum augue lectus, sit amet condimentum mauris maximus nec.
    </div>
  </div>
</Th>
<Th>
 <div class="card">
    <div class="card-header">
      Lorem Ipsum
    </div>
    <div class="card-body">
      Maecenas dictum metus in leo aliquam, nec pellentesque mauris vulputate. Phasellus dui eros, efficitur et turpis a, lacinia sollicitudin lectus. In hac habitasse platea dictumst. Sed dictum augue lectus, sit amet condimentum mauris maximus nec.
    </div>
  </div>
</Th>
</Tr></table>
</div>
 <br><br> 
 

  
<div class="div106">
<div class="div1150">
choiseas.cuvalety.ad
</Div></Div>



 <div  class="div5 "> 
 <Table><Tr>
  
        <Th>
  <div class="div1  div20 clsbox"> <hr></div>
 </Th>
<Th>
  <div class=" div1 div22"> <hr></div>
 </Th>
 <Th>
  <div class="div1 div21 "> <hr></div>
 </Th>
<Th>
  <div class=" div1 div22"> <hr></div>
 </Th><Th>
 <div class=" div1 div20"> <hr></div>
 </Th><Th>
  <div class=" div1 div21"> <hr></div>
 </Th><Th>
 <div class="div1 div20 "> <hr></div>
 </Th><Th>
  <div class=" div1 div22"> <hr>
  </div>
 </Th><Th></div>


</Tr></Table></div>

</div></div>
      
</div>
</Span>

  
  <Span id="tar2"><Br><Br><Br><Br><br><br>
  <div class="form-container">

    <form action="#">

      <div class="input-cnt">
        <i class="material-icons">person</i>
        <input type="text" placeholder="Name" name="name" />
      </div>

      <div class="input-cnt">
        <i class="material-icons">face</i>
        <input type="text" placeholder="Username" name="username" />
      </div>

      <div class="input-cnt">
        <i class="material-icons">email</i>
        <input type="text" placeholder="Email" name="email" />
      </div>

      <div class="input-cnt">
        <i class="material-icons">lock</i>
        <input type="password" placeholder="Password" name="password" />
      </div>

      <div class="input-cnt">
        <input type="submit" value="Sign Up" />
      </div>

    </form>

  </div>

  <h2 style="text-align: center"> Login </h2>
  <div class="form-container">

    <form action="#">

      <div class="input-cnt">
        <i class="material-icons">person</i>
        <input type="text" placeholder="Email or username" name="email" />
      </div>

      <div class="input-cnt">
        <i class="material-icons">lock</i>
        <input type="password" placeholder="Password" name="password" />
      </div>

      <div class="input-cnt">
        <input type="submit" value="Login" />
      </div>
   </form>
  </div>

</Span>
 <Span id="tar3">

  <div style="width: 100%"><iframe width="100%" height="600" frameborder="0" scrolling="no" marginheight="0" marginwidth="0" src="https://maps.google.com/maps?width=100%25&amp;height=600&amp;hl=en&amp;q=1%20Grafton%20Street,%20Dublin,%20Ireland+(My%20Business%20Name)&amp;t=&amp;z=14&amp;ie=UTF8&amp;iwloc=B&amp;output=embed"><a href="https://maps.app.goo.gl/uUm1s9H5oAbeRLuU6">gps vehicle tracker</a></iframe></div>


</Span><br><br>
 <Span id="tar4">

 
  <title>Play It Yourself</title>
  <style type="text/css">
    * {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
    }
    .image-container {
      margin: 0 auto; /* center the image containers */
      width: 80%;
      box-shadow: 0 15px 30px rgba(0,0,0,0.30), 0 11px 8px rgba(0,0,0,0.22); /* material box shadow */
      margin-bottom: 20px;
      transition-duration: 1s;
    }
    .image-container:hover {
      width: 90%;
      box-shadow: 0 18px 36px rgba(0,0,0,0.30), 0 14px 11px rgba(0,0,0,0.22);
    }
    /* make the images responsive */
    img {
      width: 100%;
      height: auto;
    }
    .image-description {
      padding: 0 15px 15px 15px;
      text-align: center;
    }
    
    /* lightbox stylesheet */
    .lightbox {
      display: table; /* helps us center the lightbox-content */
      transition-duration: 1s; /* duration of the fade in effect */
    
      /* make the lightbox occupy the entire page */
      position: fixed;
      top: -100%; /* hide the lightbox above the top edge */
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.7); /* black with 0.7 opacity */
    }
    .lightbox:target {
      top: 0; /* make the lightbox cover the entire page */
    }
    .lightbox-content {
      display: table-cell;
      vertical-align: middle; /* vertically center */
      text-align: center; /* horizontally center */
    }
    .close {
      /* position the CLOSE button to the top-right corner */
      position: absolute;
      top: 10px;
      right: 10px;
    
      /* style the close button */
      font-size: 20px;
      font-weight: 300;
      text-decoration: none;
      color: white;
    }
    
    /* make the image responsive */
    .lightbox img {
      max-width: 100%;
      height: auto;
    }
  </style>
</head>
<body>
  <h1 style="text-align: center"> May advertise</h1>
  <div class="gallery">
  
    <div class="image-container" id="container1">
      <a href="#image1"><img src="images/road.jpg" /></a>
      <p class="image-description"> Lorem ipsum dolor sit amet. </p>
    </div>
  
    <div class="image-container" id="container2">
      <a href="#image2"><img src="images/snow.jpg" /></a>
      <p class="image-description"> Lorem ipsum dolor sit amet. </p>
    </div>
  
    <div class="image-container" id="container3">
      <a href="#image3"><img src="images/city.jpg" /></a>
      <p class="image-description"> Lorem ipsum dolor sit amet. </p>
    </div>
  
    <div class="image-container" id="container4">
      <a href="#image4"><img src="images/blue-planet.jpg" /></a>
      <p class="image-description"> Lorem ipsum dolor sit amet. </p>
    </div>
  
  </div>
  
  <div class="lightbox" id="image1">
    <a href="#" class="close">CLOSE</a>
    <div class="lightbox-content">
      <img src="images/road.jpg" />
    </div>
  </div>
  
  <div class="lightbox" id="image2">
    <a href="#" class="close">CLOSE</a>
    <div class="lightbox-content">
      <img src="images/snow.jpg" />
    </div>
  </div>
  
  <div class="lightbox" id="image3">
    <a href="#container3" class="close">CLOSE</a>
    <div class="lightbox-content">
      <img src="images/city.jpg" />
    </div>
  </div>
  
  <div class="lightbox" id="image4">
    <a href="#container4" class="close">CLOSE</a>
    <div class="lightbox-content">
      <img src="/storage/emulated/0/Background Eraser/BackgroundEraser_20250302_233555648.png
" />
    </div>
  </div>

</Span>


   



 
 
   
  
   



  



  <Span id="tar5">
  <Br><Br><Br><Br><Br><Br><Br><Br>
  <Center><strong>
 <font color="purple">
 
 <div class="div23 topright ">
<table><Tr>
 <Th> <!--Starts with no sound-->
<video width="80"height="70"muted="true" controls autoplay="true" src="
 /storage/emulated/0/DCIM/Camera/VID_20250303_112556.mp4
"> </video></Th>
 <Th>
  <div class=" div04">
<img src="/storage/emulated/0/Background Eraser/BackgroundEraser_20250302_233555648.png" /> 
</Div>
</Th>
<Th>
 <!--Starts with no sound-->
<video width="80"height="70"muted="true" controls autoplay="true" src="
 /storage/emulated/0/DCIM/Camera/VID_20250303_112556.mp4
"> </video>
</th>
</tr></Table>
  <div class="div24 topleft">
<a href="#tar6"><Center>pop.forsiling
</Center></A></div></div>
</Center>
   <br>
   <Center>
  
  <div class="div23 topright ">
<table><Tr>
 <Th> <!--Starts with no sound-->
<video width="80"height="70"muted="true" controls autoplay="true" src="
 /storage/emulated/0/DCIM/Camera/VID_20250303_112556.mp4
"> </video></Th>
 <Th>
  <div class="div04">
<img src="/storage/emulated/0/Background Eraser/BackgroundEraser_20250302_233555648.png" /> 
</Div>
</Th>
<Th>
 <!--Starts with no sound-->
<video width="80"height="70"muted="true" controls autoplay="true" src="
 /storage/emulated/0/DCIM/Camera/VID_20250303_112556.mp4
"> </video>
</th>
</tr></Table>
  <div class="div24 topleft">
<a href="#tar16"><Center>electrisiyan</Center></A></div></div>
</Center><br>
  <Center>
  
  <div class="div23 topright ">
<table><Tr>
 <Th> <!--Starts with no sound-->
<video width="80"height="70"muted="true" controls autoplay="true" src="
 /storage/emulated/0/DCIM/Camera/VID_20250303_112556.mp4
"> </video></Th>
 <Th>
  <div class="div04">
<img src="/storage/emulated/0/Background Eraser/BackgroundEraser_20250302_233555648.png" /> 
</Div>
</Th>
<Th>
 <!--Starts with no sound-->
<video width="80"height="70"muted="true" controls autoplay="true" src="
 /storage/emulated/0/DCIM/Camera/VID_20250303_112556.mp4
"> </video>
</th>
</tr></Table>
  <div class="div24 topleft">
<a href="#tar11"><Center>wol.penting</Center></A></div></div>
</Center>

</span>






 <Span id="tar6"><Br><Br><Br><Br><Br>
<div class="div107">
<Hr><Hr>
<center><strong>choose.yorr aal tayip pop.categry</strong><i><u>
</Center>
<Hr>
<center>
<A href="#tar7"><Center>pop.forsiling
</A></center>
<Hr>
<center>Pop.paning</Center><Hr>
<center>Pop.plaster<Hr></Center>
<center>
Pop.digayin<hr></Center><center>
Pop.molding<hr></Center><center>
Pop.border<Hr></Center><center>
Pop.biding<Hr></Center><center>
Pop.fool <hr></Center>
<center>Pop.aarch<hr></Center>

</div>
</Span>
  


 <Span id="tar7">
 <Br><Br><Br><Br><Br><Br>

<hr><Center>
<div class="div102">1.de.servise.</div>
</Center><Hr>
<center><div class="div102">
<A href="#tar8">done</A>
</div></center>
<Hr>
<Center><div class="div102">
full.contrekte..</div></center>
<hr>
<center><div class="div102">
<A href="#tar8">done</A>
</div></center><Hr>

</Span>

 <Span id="tar8">
 <Br><Br><Br><Br><Br>
 
<div class="div104">
<hr>
<Center>
kontekter.fixed.rete</center><Hr>
<Center>forsiling</Center><Hr>
<Center>70.to.120.Rs.</Center><Hr>
<Center>squvayar.fut</Center><Hr>
<Center>digayan.raning.</Center><Hr>
<Center>xtraa.charges</Center><Hr>
<Center>with.Material</Center><Hr>

<Center><A href="#tar9">
<button>don</button></A></Center>

</div>

</Span>





 <Span id="tar9"><Br><Br><Br><Br><br>

<div class="div105">
<Center>choiseas.online.charges.
</center>
<hr>
<center>baay.20.Rs.</center>
<hr><hr>
<br><br><br><br><br><br><br><br><br><br><br><br>

<hr><hr>
<center><A href="#tar10">
<button>choiseas.pe</button></A>
</center><hr>
</div>

</Span>


</font>

 <Span id="tar10"><br><br><Br><Br><Br><br><br>
<center><div class="div103 topright  bottomright ">
<font color="">
online.worker.kontekte
</font></center>
<div class="div08 btn">


<Table><tr>
<th>
<div class="div02">s</div>
</th>
<th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.
<smaal><pre>spiriyanse.27.eyars.mesan
</smaal></pre></Strong>
</th>
<th>
<div class="div07 topright">
<smaal>byge<br>.root</smaal></div>
<center><i class="glyphicon glyphicon-thumbs-up"></i>

</div></th></tr></Table>

<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>

<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>
<Table><tr>
<th>
<div class="div02">s</div>
</th><th>
<div class="div102"><b>
<Strong>altaab.nerul.9594110524.</Strong><pre><smaal>spiriyanse.27.eyars.mesan</smaal></pre></div>
</th><th>
<div class="div07"><smaal>byge<br>.root
</smaal><center>
<i class="glyphicon glyphicon-thumbs-up"></i>
</div></th></tr></Table>



</div></div>

<hr><center><A href="#tar1">
CLOSE</A></center>


</Span>




 <Span id="tar11"><Br><Br><Br><Br>
111111111
<A href="#tar12">done</A>
</Span>
 <Span id="tar12"><Br><Br><Br><Br>
22222222
<A href="#tar13">done</A>
</Span>
 <Span id="tar13"><Br><Br><Br><Br>
33333333
<A href="#tar14">done</A>
</Span>
 <Span id="tar14"><Br><Br><Br><Br>
4444444
<A href="#tar15">done</A>
</Span>

 <Span id="tar16"><Br><Br><Br><Br>
111111111
<A href="#tar17">done</A>
</Span>
 <Span id="tar17"><Br><Br><Br><Br>
22222222
<A href="#tar18">done</A>
</Span>
 <Span id="tar18"><Br><Br><Br><Br>
33333333
<A href="#tar19">done</A>
</Span>
 <Span id="tar19"><Br><Br><Br><Br>
4444444
<A href="#tar20">done</A>
</Span>














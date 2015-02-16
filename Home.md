This project contains 2 technologies : PHP (5.4), Javascript

The goal is to create a site that gives a Game Master the possibility to create and modify sheets of characters in a RPG.


body {
    width: 99%;
    text-align: center;
}

.inline-block {
    display: inline-block;
}

#left {
    float: left;
    width: 25%;
}

#right {
    float: right;
    width: 25%;
}

#content {
    width: 50%;
}

#top-left {
    float: left;
}

#top-right {
    float: right;
    text-align: right;
}

#inner-content {
}

<!DOCTYPE html>
<html>
  <head>
    <title>Mariage Anne-Laure et Florian</title>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <!-- HEADER -->
    <div id="header">
      <h1>
        Mariage Anne-Laure et Florian<br>
        03-10-2015
      </h1>
    </div>
    <hr>
    <!-- LEFT -->
    <div id="left" class="inline-block">

    </div>
    <!-- CONTENT -->
    <div id="content" class="inline-block">
      <div id="top-left">Mme et Mr Fr&eacute;g&egrave;re</div>
      <div id="top-right">Mme Claire Davy et<br>Mr Durrieu de Madron</div>
      <div id="inner-content">
        <p>Ont la joie de vous annoncer qu'ils marient leurs enfants</p>
        <h2>Anne-Laure et Florian<br>
        le 03-10-2015</h2>
        <p>A 16h en l'&eacute;glise Saint Lambert de Vaugirard</p>
        <p><small>La messe sera c&eacute;l&eacute;br&eacute;e par le p&egrave;re TdB</small><p>
        <img src="http://files1.structurae.de/files/photos/64/paris_15eme_arrondissement/p1170927.jpg">
        <p>La c&eacute;l&eacute;bration se poursuivra sur la p&eacute;niche "Le Tennessee" Quai de Javel &agrave; partir de 19h</p>
        <img src="http://www.cargos-paquebots.net/Navigation_fluviale/Seine_Paris_08-2012/Photos/Seine-Paris_17-08-2012/390-TENNESSEE.jpg" width="400px">
        <img src="http://www.cargos-paquebots.net/Navigation_fluviale/Seine_Paris_08-2012/Photos/Seine-Paris_17-08-2012/390-TENNESSEE.jpg" width="400px">
      <div>
    </div>
    <!-- RIGHT -->
    <div id="right" class="inline-block">
    </div>
  </body>
</html>
https://developers.google.com/maps/documentation/javascript/tutorial
<!DOCTYPE html>
<html lang="en">
  <head>

    <!-- Declared Vars To Go Here -->

    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <!-- Metadata -->
    <meta name="description" content="">
    <meta name="author" content="">

    <link rel="icon" href="mysource_files/favicon.ico">

    <!-- Page Name and Site Name -->
    <title>Page Name - Squiz Matrix HTML Example</title>

    <!-- CSS -->
    <link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" rel="stylesheet">
    <link href="mysource_files/style.css" rel="stylesheet">

<style>
h1 {
  text-align: center;
}
h2 {
  text-align: left;
}
li::before {content: counter(li); color: red;
  display: inline-block; width: 1em;
  margin-left: -1em}

a {
    color:#000;
    text-decoration:none;
}
a:hover {
    text-decoration:underline;
}
a:visited {
    color:#000;
}

.nav li.active a {
    color:#fff;
    font-weight:bold;
}
#home.active, #contract.active{
    background-color : blue;
	font-weight:bold
}

.active a {
    background-color: green !important;
}
</style>
  </head>

  <body>

    <div class="container">

      <header class="header clearfix" style="background-color: #ffffff">

        <!-- Main Menu -->
        <!--<nav>
          <ul class="nav nav-pills pull-right">
            <li class="active"><a href="#">Home</a></li>
            <li><a href="#">About</a></li>
            <li><a href="#">Contact</a></li>
          </ul>
        </nav>-->

        <!-- Site Name -->
        <h1><b>Product Knowledge Demo </b></h1>

        <!-- Breadcrumbs -->
        <!--<ol class="breadcrumb">
          <li><a href="#">Home</a></li>
          <li><a href="#">Level 1</a></li>
          <li class="active">Level 2</li>
        </ol>-->

      </header>

      <div> 
	  <br> </br>
	  </div>
	  
      <div class="page-heading">
        <!-- Page Heading -->
        <h2 class="h5 text-muted"><b>Click the link to view the product demos </b>(Video opens in popup)</h2>
      </div>
	
	<div class="row">
        <!--<div class="col-sm-3">-->

          <!-- Sub Navigation -->
          <ul class="nav nav-pills nav-stacked">
            <!--<li class="active" text="Amway Chyawanprash by NUTRILITE   Immunity booster"><a   target="_blank"href="https://watch.wave.video/60f5000346e0fb000151a38b">Amway Chyawanprash by NUTRILITE   Immunity booster</a></li>
           <iframe title="vimeo-player" src="https://player.vimeo.com/video/576073308" width="640" height="640" frameborder="0" allowfullscreen dnt=false byline=false></iframe>-->
			<li class="active" id="active"><a  href="#" target="popup" 
  onclick="window.open('https://player.vimeo.com/video/576073308','popup','width=800,height=800'); return false;">Amway Chyawanprash by NUTRILITE   Immunity booster</a>
			<li id="active" ><a href="#" target="popup" 
  onclick="window.open('https://player.vimeo.com/video/576073265','popup','width=800,height=800'); return false;">Nutrilite Kids Drink</a>
			
			<li id="active"><a href="#" target="popup" 
  onclick="window.open('https://player.vimeo.com/video/576072942','popup','width=800,height=800'); return false;">Improving Immunity with Dr Priyanka Rohatgi</a>

			<li id="active"><a href="#" target="popup" 
  onclick="window.open('https://player.vimeo.com/video/576072890','popup','width=800,height=800'); return false;">Boost our Immunity through Amway product By Dr Gauhar Vatsyan</a>

			<li id="active"><a href="#" target="popup" 
  onclick="window.open('https://player.vimeo.com/video/576072556','popup','width=800,height=800'); return false;">NUTRILITE® Salmon Omega 3 _ Amway India _ Training Video</a>

			
			</li>
          </ul>

      <!--  </div>-->

        <div class="col-sm-6">

        <div class="page-contents">

      <!--      <h2>Sub Heading</h2>
            <p>Donec id elit non mi porta gravida at eget metus. Maecenas faucibus mollis interdum.</p>
            <h4>Sub Heading</h4>
            <p>Morbi leo risus, porta ac consectetur ac, vestibulum at eros. Cras mattis consectetur purus sit amet fermentum.</p>
            <h4>Sub Heading</h4>
            <p>Maecenas sed diam eget risus varius blandit sit amet non magna.</p>-->

          </div>

        </div>

        <div class="col-sm-3">

          <!--<h2>Login</h2>

          <h2>Search</h2> -->

        </div>

      </div>
      <div> 
	  <br> </br>
	  </div>

      <footer class="footer">
        <p class="pull-right">
          <!-- Last Updated Design Area-->
          Last Updated: Wednesday, July 19, 2021
		  </p>
        <p>&copy; 2021 Company, Inc.</p>
      </footer>

    </div> <!-- /container -->

  </body>
</html>
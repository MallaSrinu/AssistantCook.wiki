<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title>Assistant Cook</title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
    <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
    <style>
        body {
            background-color:lightcyan;
        }
        .Text1{
            font-size:40PX;
        }
    </style>
    <script>
        function toggleMe(a) {
            
            var e = document.getElementById(a);
            if (!e) return true;
            if (e.style.display == "none")
            {
                e.style.display = "block"
            }
            switch(a)
            {
                case "Home":
                    a1 = "ChefDetails";
                    ShowHide(a1);
                    a2 = "ContactUs";
                    ShowHide(a2);
                    ShowHide('Hyderabad'); ShowHide('Pune'); ShowHide('Mumbai');
                    break;
                case "ChefDetails":
                    a1 = "Home";
                    ShowHide(a1);
                    a2 = "ContactUs";
                    ShowHide(a2);
                    SelectCity('Pune');
                    break;
                case "ContactUs":
                    a1 = "ChefDetails";
                    ShowHide(a1);
                    a2 = "Home";
                    ShowHide(a2);
                    ShowHide('Hyderabad'); ShowHide('Pune'); ShowHide('Mumbai');
                    break;
            }
            return true;
        }
        function ShowHide(a) {
            var e = document.getElementById(a);
            if (!e) return true;
            if (e.style.display == "none") {

            }
            else {
                e.style.display = "none"
            }
        };

        function SelectCity(a) {

            var e = document.getElementById(a);
            if (!e) return true;
            if (e.style.display == "none") {
                e.style.display = "block"
            }
            switch (a) {
                case "Pune":
                    a1 = "Hyderabad";
                    ShowHide(a1);
                    a2 = "Mumbai";
                    ShowHide(a2);
                    break;
                case "Mumbai":
                    a1 = "Hyderabad";
                    ShowHide(a1);
                    a2 = "Pune";
                    ShowHide(a2);
                    break;
                case "Hyderabad":
                    a1 = "Pune";
                    ShowHide(a1);
                    a2 = "Mumbai";
                    ShowHide(a2);
                    break;
            }
            return true;
        }
    </script>

</head>
<body  onload="toggleMe('Home'), ShowHide('Hyderabad'), ShowHide('Pune'), ShowHide('Mumbai');" >


    <nav class="navbar navbar-inverse">
        <div class="container-fluid">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#myNavbar">
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="#">Assistant Cook</a>
            </div>
            <div class="collapse navbar-collapse" id="myNavbar">
               
                <ul class="nav navbar-nav navbar-right">
                    <li><a href="#"><span class="glyphicon glyphicon-user"></span> Sign Up</a></li>
                    <li><a href="#"><span class="glyphicon glyphicon-log-in"></span> Login</a></li>
                </ul>
                <ul class="nav navbar-nav navbar-right">
                    <li><a id="HomeLink" onclick="toggleMe('Home');">Home</a> </li>
                    <li><a class="Chef" onclick="toggleMe('ChefDetails');">Chef Details</a></li>
                    <li><a class="Contact" onclick="toggleMe('ContactUs');">Contact Us</a></li>
                </ul>
            </div>
        </div>
    </nav>

      <section id="Home">
        <div class="container" id="Home1">
            <div class="row">
                <h1>HOME</h1>
                <div class="col-lg-12 text-center">
                    <h2 style="color:red">Stylish Portfolio is the perfect theme for your next project!</h2>
                    <p style="color:red" class="lead">This theme features some wonderful photography courtesy of <a target="_blank" href="http://join.deathtothestockphoto.com/">Death to the Stock Photo</a>.</p>
                </div>
            </div>
            <!-- /.row -->
        </div>
        <!-- /.container -->
    </section>

    <section id="ChefDetails">
        <div class="container">
            <div class="row">
                <h1>ChefDetails</h1>
                <div >
                    <div class="dropdown">
                        <button class="btn btn-default dropdown-toggle" type="button" id="dropdownMenu1" data-toggle="dropdown" aria-haspopup="true" aria-expanded="true">
                            Dropdown
                            <span class="caret"></span>
                        </button>
                        <ul class="dropdown-menu" aria-labelledby="dropdownMenu1">
                            <li><a  onclick="SelectCity('Pune');">Pune</a></li>
                            <li><a onclick="SelectCity('Hyderabad');">Hyderabad</a></li>
                            <li><a onclick="SelectCity('Mumbai');">Mumbai</a></li>
                            
                        </ul>
                    </div>
                </div>
            </div>
            <!-- /.row -->
        </div>
        <!-- /.container -->
    </section>

    <section id="ContactUs">
        <div class="container">
            <div class="row">
                <h1>ContactUs</h1>
                <div class="col-lg-12 text-center">
                    <h2>Stylish Portfolio is the perfect theme for your next project!</h2>
                    <p class="lead">This theme features some wonderful photography courtesy of <a target="_blank" href="http://join.deathtothestockphoto.com/">Death to the Stock Photo</a>.</p>
                </div>
            </div>
            <!-- /.row -->
        </div>
        <!-- /.container -->
    </section>
    <section id="Pune">
        <table class="table" style="padding:5px">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>ContactNo</th>
                    <th>Veg/NonVeg</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>John</td>
                    <td>Doe</td>
                    <td>john@example.com</td>
                </tr>
                <tr>
                    <td>Mary</td>
                    <td>Moe</td>
                    <td>mary@example.com</td>
                </tr>
                <tr>
                    <td>July</td>
                    <td>Dooley</td>
                    <td>july@example.com</td>
                </tr>
            </tbody>
        </table>
    </section>
    <section id="Hyderabad">
        <table class="table">
            <thead>
                <tr>
                    <th>Firstn5555555ame</th>
                    <th>Lastname</th>
                    <th>Email</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>John</td>
                    <td>Doe</td>
                    <td>john@example.com</td>
                </tr>
                <tr>
                    <td>Mary</td>
                    <td>Moe</td>
                    <td>mary@example.com</td>
                </tr>
                <tr>
                    <td>July</td>
                    <td>Dooley</td>
                    <td>july@example.com</td>
                </tr>
            </tbody>
        </table>
    </section>
    <section id="Mumbai">
        <table class="table">
            <thead>
                <tr>
                    <th>Fir52525stname</th>
                    <th>Lastname</th>
                    <th>Email</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>John</td>
                    <td>Doe</td>
                    <td>john@example.com</td>
                </tr>
                <tr>
                    <td>Mary</td>
                    <td>Moe</td>
                    <td>mary@example.com</td>
                </tr>
                <tr>
                    <td>July</td>
                    <td>Dooley</td>
                    <td>july@example.com</td>
                </tr>
            </tbody>
        </table>
    </section>
</body>
</html>

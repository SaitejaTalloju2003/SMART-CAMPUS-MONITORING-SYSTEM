<?php
session_start();

if (isset($_SESSION['username'])) {

?>

    <!DOCTYPE html>

    <html lang="en">

    <head>

        <meta charset="UTF-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <link rel="stylesheet" href="./assets/css/style.css?v=<?php echo filemtime('./assets/css/style.css') ?>" />
        <link rel="stylesheet" href="./assets/css/all.css">

        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
        <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@500&display=swap" rel="stylesheet">

        <title>Home</title>

        <link rel="stylesheet" href="https://unpkg.com/aos@next/dist/aos.css" />

    </head>

    <body onload="loader()" style="overflow: hidden !important;">

        <div id="Loading"></div>

        <!-----start Hearder section----->

        <div id="hearder" data-aos="fade-up" data-aos-anchor-placement="top-bottom">
            <div class="contenier">
                <nav>

                    <h1 alt="logo" class="logo" data-aos="zoom-in">BHARAT <span>INSTITUTE</span></h1>

                    <ul id="sidmenu">
                        <li>
                            <p style="font-weight: bold; font-size: 18px;"><i class='fas fa-user-circle' style='font-size:24px'></i> Hello, <?php echo $_SESSION['name']; ?></p>
                        </li>

                        <li><a href="logout.php">Log-out</a></li>
                        <i class="fa-solid fa-xmark" onclick="closemenu()"></i>
                    </ul>

                    <i class="fa-solid fa-bars" onclick="openmenu()"></i>

                </nav>

                <div class="hearder-text" data-aos="fade-right" data-aos-offset="300" data-aos-easing="ease-in-sine">

                    <p></p>

                    <h1>Smart Campus <br><span>Monitoring System</span></h1>
                </div>

                <div class="btndiv">

                    <button class="btn" onclick="window.location.href = './main/appliances.php'">APPLIANCES</button>

                    <button class="btn" onclick="window.location.href = './main/cctv.php'">CCTV</button>

                    <button class="btn" onclick="window.location.href = './main/status.php'">STATUS</button>
                </div>

            </div>

        </div>
        </div>

        <!-----End Hearder section----->
        <script>
            var preloader = document.getElementById("Loading");

            function loader() {

                preloader.style.display = 'none';

            }
        </script>



        <script>
            var tablinks = document.getElementsByClassName("tab-links");

            var tabcontents = document.getElementsByClassName("tab-contents");

            function opentab(tabname) {

                for (tablink of tablinks) {

                    tablink.classList.remove("active-link");

                }

                for (tabcontent of tabcontents) {

                    tabcontent.classList.remove("active-tab");

                }

                event.currentTarget.classList.add("active-link");

                document.getElementById(tabname).classList.add("active-tab");

            }
        </script>



        <!-- aos data  -->

        <script src="https://unpkg.com/aos@next/dist/aos.js"></script>

        <script>
            AOS.init({

                duration: 900,

            });
        </script>

        <script>
            var sidmenu = document.getElementById("sidmenu");

            function openmenu() {

                sidmenu.style.right = "0";

            }

            function closemenu() {

                sidmenu.style.right = "-200px";

            }
        </script>

    </body>

    </html>
<?php
} else {
    header("Location: ./");
    exit();
}
?>
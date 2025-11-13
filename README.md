# manik-2025-11-13
<b>
Manik Bomjan tamang
<?php
session_start();
$err=[];
if(isset($_SESSION["error"])&&!empty($_SESSION["error"])){
$err=$_SESSION["error"];//all erroe in error but you can use seperately
unset($_SESSION["error"]);
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form Submission to database</title>
    <link rel="stylesheet" href="op.css">
</head>
<body>
     <form action="sessiologic.php"method="post">
        <div id="outer">
            <div class="one">
                <label for="name">Enter your Name</label>
                <input type="text"name="name"id="name"placeholder="Name"vlaue="<?php echo isset($name)?$name:""; ?>">
                <span class="two"> <?php echo isset($err["name"])?$err["name"]:"" ;?> </span> 
            </div>
            <div class="one">
                <label for="email">Enter your E-Mail</label>
                <input type="email"name="email"id="email"placeholder="E_mail">
                <span class="two"><?php echo isset($err["email"])?$err["email"]:"";  ?></span>
            </div>
            <div class="one">
                <label for="password">Enter your Password</label>
                <input type="password"name="password"id="password"placeholder="Password">
                <span class="two"><?php echo isset($err["password"])?$err["password"]:""; ?></span>
            </div>
            <div id="button">
                <input type="submit"name="submit"value="submit">
            </div>
        </div>
     </form>
</body>
</html>

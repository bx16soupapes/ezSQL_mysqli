# ezSQL
Fork of ezSQL_mysqli in simple way in One File!

Fork of ezSQL mysqli by Justin Vincent simplified in one file.

Can work with PHP 8.2 > 

include_once "ezSQL_mysqli.php"; <br><br>
$db = new ezSQL_mysqli('username','password','database','localhost');

$rs = $db->get_results("SELECT * FROM test");<br>
foreach ($rs as $usuario) {
<br>&nbsp;&nbsp;&nbsp;&nbsp;echo "&#60;li&#62;$usuario->id $usuario->nombre $usuario->telefono  $usuario->pais";  
}

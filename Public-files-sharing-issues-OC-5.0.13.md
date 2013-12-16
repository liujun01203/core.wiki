PdfViewer on OC 5.0.13 not works, issue with public PDF sharing.
The problem with the way public share , is more specifically associated with the user session . A work solution found for me solve this problem is as follows:

[apps/files_pdfviewer/viewer.php]
Remove the check authenticated user on line 2
/ / OCP \ User :: checkLoggedIn ( ) ;

After Line 6 added a check to see if there is a logged in user , if there is no attribute session user_id
for a standard system user with read-only permissions .
if($_GET['isPublic'] == 1) {
	$_SESSION['user_id'] = 'username';
}

[ apps / files_sharing / templates / public.php ]
It is necessary to keep the name of the shared directory , then assign the directory name
shared to a variable of type hidden by adding the following lines after line 7

<input type="hidden" id="isPublic" name="isPublic" value="1">
<input type="hidden" name="shared" value="<?php echo $_COOKIE['shareDir'] ?>" id="shared">

[core / js / js.js ]
Added after line 639 an ajax php script to call a function

function setSession(SessionName, SessionValue) {
  $.ajax({
   type: "POST",
   url: "setsession.php",
   data: {
    "SessionName" : SessionName,
    "SessionValue" : SessionValue
   },
  });
}

Call the function when loading the DOM
$(document).ready(function(){
	if($('#isPublic').val() == 1 && ($('#dir').val() == "" || $('#dir').val() == "/")){
		setSession('shareDir',$('#filename').val())
	}
....

create file setsession.php in the folder where it was installed ownCloud
<?php
session_start();
$SessionName = $_REQUEST["SessionName"];
$SessionValue = $_REQUEST["SessionValue"];
$_SESSION[$SessionName] = $SessionValue;
setcookie($SessionName,$SessionValue);
?>

[apps / files_pdfviewer / js / loader.js ]
Delete the contents of lines 13 to 28 and add the content below

if($('#isPublic').val()){
			
   if($('#dir').val() == "" || $('#dir').val() == "/"){
      var url = '/Shared/'+$('#shared').val();
   } 
   else {
      var url = '/Shared/'+$('#shared').val()+$('#dir').val();	
   }
			
   var viewer = OC.linkTo('files_pdfviewer', 'viewer.php')+'?dir='+encodeURIComponent(url).replace(/%2F/, '/')+'&file='+encodeURIComponent(filename.replace('&', '%26'))+'&isPublic='+$('#isPublic').val();
}
else {
   var viewer = OC.linkTo('files_pdfviewer', 'viewer.php')+'?dir='+encodeURIComponent(dir).replace(/%2F/, '/')+'&file='+encodeURIComponent(filename.replace('&', '%26'));
}


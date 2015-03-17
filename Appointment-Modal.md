Doctible Appointment Modal
=========
This javascript plugin depends on jQuery, so please make sure your site has jQuery included.
 
### Install

0) If you don't have jQuery included, please include the following snippet:
```
    <script type="text/javascript" src="https://code.jquery.com/jquery-1.11.2.min.js"></script>
```
1) Place the copy the following snippet in the HTML header after inclusion of jQuery library
```
   <script type="text/javascript" src="https://www.doctible.com/v1/doctible.js"></script>
   <script type="text/javascript”>
      $(function () { $('#doctible-appointment').appointmentPopup(['anu-raj']); });
   </script>
```
 
2) Copy the following div where you'd like to place the "Book Appointment" button.
 
```
   <div id="doctible-appointment"></div>
```
 
3) Refresh your page, and that's it!
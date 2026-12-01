# Ex04 Time Table
## Date:01/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html> 
<head>
    <title>Timetable</title>
</head>            
<title>Google <div class="Timetable"></div></title>
    <body> 
     <center> 
     <img src="logo.png" height="150" width="800">
     </center>
      <h3 align="center">  SLOT TIME TABLE - STUDENT NAME:LOKESH B ( ROLL NO.26013206 ) </h3>
        <table align="center" border="5" cellpadding="6" cellspacing="2" bgcolor="cyan">
        <tr align="center">
          <th bgcolor="yellow">Day</th>    
          <th bgcolor="yellow">8-9:30</th>
          <th bgcolor="yellow">9:45-11:15</th>
          <th bgcolor="yellow">11:30-1</th>
          <th bgcolor="yellow">1:15-2:45</th>
          <th bgcolor="yellow">3-4:30</th>
        </tr>
        <tr align="center">
           <th bgcolor="yellow">MONDAY </th>
           <td>PYTHON  </td>
           <td>BEEE   </td>
           <td rowspan="6">L<br>U<br>N<br>C<br>H </td>
           <td>WEB DEVELOPMENT    </td>
           <td>FREE SLOT  </td>
        </tr>
        <tr align="center">
            <th bgcolor="yellow">TUESDAY  </th>
            <td>PYTHON </td>
            <td>EDM</td>
            <td>FREE SLOT  </td>
            <td>FREE SLOT </td>
         </tr> 
         <tr align="center">
            <th bgcolor="yellow">WEDNESDAY </th>
            <td>PYTHON </td>
            <td>FREE SLOT </td>
            <td>FREE SLOT </td>
            <td>FREE SLOT </td>
         </tr> 
         <tr align="center">
            <th bgcolor="yellow">THURSDAY  </th>
            <td>COMMUNICATIVE ENGLISH</td>
            <td>WEB DEVELOPMENT </td>
            <td>CALCULUS AND MATRIX   </td>
            <td>EDM </td>
         </tr>
          <tr align="center">
            <th bgcolor="yellow">FRIDAY    </th>
            <td>CDS  </td>
            <td>FREE SLOT  </td>
            <td> WEB DEVELOPMENT  </td>
            <td>FREE SLOT</td>
         </tr>
         <tr align="center">
            <th bgcolor="yellow">SATURDAY  </th>
            <td>CALCULUS AND MATRIX </td>
            <td>FREE SLOT  </td>
            <td>COMMUNICATIVE ENGLISH </td>
            <td>FREE SLOT </td>
         </tr>
        </table>
        <br> 
        <table border="5" cellpadding="7" cellspacing="2" align="center">
         <tr>
           <th><h4>S.NO</h4></th>    
           <th><h4>SUBJECT CODE </h4></th>
           <th><h4>SUBJECT NAME </h4></th>
         </tr>
         <tr>
            <th>1.</th>
            <td>26ODJ105</td>
            <td>PYTHON   </td>
         </tr>
         <tr>
             <th>2.</th>
             <td>26ODJ166</td>
             <td>BEEE  </td>
          </tr> 
          <tr>
             <th>3.</th>
             <td>26ODJ125</td>
             <td>WEB DEVELOPMENT </td>
          </tr> 
          <tr>
             <th>4.</th>
             <td>26ODJ039</td>
             <td>EDM </td>
          </tr>
           <tr>
             <th>5.</th>
             <td>26ODJ109</td>
             <td>COMMUNICATIVE ENGLISH </td>
          </tr>
          <tr>
             <th>6.</th>
             <td>26ODJ022</td>
             <td>CALCULUS AND MATRIX  </td>
          </tr>
          <tr>
             <th>7.</th>
             <td>26ODJ056</td>
             <td>CDS </td>
          </tr>
         </table>   
    </body>
</html>
```

## OUTPUT
![alt text](image-1.png)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.

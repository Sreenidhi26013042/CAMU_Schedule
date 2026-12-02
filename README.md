# Ex08 CAMU Schedule using Bootstrap
## Date:02.12.26

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```<html>
    <head>
        <title>
            web
        </title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <h1>SLOT TIME TABLE-SREENIDHI S.S (26013042)</h1>
    <table class="table table-bordered">
        <tr class="bg-warning">
            <th>Day/Time</th>
            <th>MONDAY</th>
            <th>TUESDAY</th>
            <th>WEDNESDAY</th>
            <th>THURSDAY</th>
            <th>FRIDAY</th>
            <th>SATURDAY</th>
        </tr>
        <tr class="bg-primary">
            <td >8-9:30</td>
            <td>python</td>
            <td>free slot</td>
            <td>FWAD</td>
            <td>python</td>
            <td>python</td>
            <td>cyber law</td>
        </tr>
        <tr class="bg-primary">
            <td >9:45-11:15</td>
            <td>FWAD</td>
            <td>EDM</td>
            <td>free slot</td>
            <td>GERMAN</td>
            <td>free slot</td>
            <td>GERMAN</td>
        </tr>
        <tr class="bg-primary">
            <td >11:15-1</td>
            <td colspan="6" align="center">lunch</td>
        </tr>
        <tr class="bg-primary">
            <td >1:15-2:44</td>
            <td>free slot</td>
            <td>FWAD</td>
            <td>free slot</td>
            <td>cyber law</td>
            <td>free slot</td>
            <td>free slot</td>
        </tr>
        <tr class="bg-primary">
            <td >3-4:30</td>
            <td>EMPD</td>
            <td>free slot</td>
            <td>CA</td>
            <td>EDM</td>
            <td>CA</td>
            <td>EMPD</td>
        </tr>
    </table>
     <br><br><br>
     <table class="table table-bordered">
        <tr class="bg-success">
            <th>S.NO</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>
        <tr>
            <td>1</td>
            <td>19AI301</td>
            <td>Python Programming (python)</td>
        </tr>
        <tr>
            <td>2
            </td>
            <td>19AI303</td>
            <td>Engineering Mechanics and Product Development (EMPD)</td>
        </tr>
        <tr>
            <td>3</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development(FWAD)</td>

        </tr>
        <tr>
            <td>4</td>
            <td>19AI302</td>
            <td>Engineering Design and Modelling (EDM)</td>
        </tr>
        <tr>
            <td>5</td>
            <td>19AI305</td>
            <td>Computer Architecture (CA)</td>
        </tr>
        <tr>
            <td>6</td>
            <td>19GE626</td>
            <td>German Language A1 Basic (GERMAN)</td>
        </tr>
        <tr>
            <td>7</td>
            <td>19CS418</td>
            <td>Cyber law and compliance (cyber law)</td>
        </tr>
    </table>
    </body>
</html>
```


## OUTPUT:
![alt text](image.png)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

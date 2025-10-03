# Khyber-afk.github.io
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
         <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>My Wellness Hub - Patient Dashboard</title>       
        <picture> 
            <div style="text-align: right;"><!--Did a div to carry the profile picture to the right-->
            <source srcset="https://png.pngtree.com/png-vector/20191110/ourmid/pngtree-avatar-icon-profile-icon-member-login-vector-isolated-png-image_1978396.webp" type="image/webp">
         <img src="https://png.pngtree.com/png-vector/20191110/ourmid/pngtree-avatar-icon-profile-icon-member-login-vector-isolated-png-image_1978396.jpg" alt="Profile Picture" width="100" height="100">
         </div>
         <source media="(min-width:480px)" srcset="https://static.vecteezy.com/system/resources/previews/009/865/860/non_2x/medical-healthcare-banner-background-with-stethoscope-and-flowers-in-the-pocket-greeting-card-design-for-international-doctor-day-with-place-for-text-vector.jpg" width="100%" height="200">
        <img src="https://static.vecteezy.com/system/resources/previews/009/865/860/non_2x/medical-healthcare-banner-background-with-stethoscope-and-flowers-in-the-pocket-greeting-card-design-for-international-doctor-day-with-place-for-text-vector.jpg" alt="Health Banner" width="100%" height="100">
        </picture>
    </head>
    
    <body>
        <div style="text-align: center;"><!--Did a div to center the welcome message-->
            <h1>Welcome to Your Wellness Hub</h1>
        </div>
        <p>Your 'My Wellness Hub' is your personalized dashboard for managing health and wellness.<br><br>This will display:
            <ul> <!--Created a list so that I could "list" the purposes of the dashboard-->
                <li>Your vital signs</li>
                <li>Lab Results</li>
                <li>Personal Information</li>
                <li>Medication List</li>
                <li>Lifestyle Choices</li>
                <li>Provide personalized health resources</li>
            </ul>
        </p>
  
        <table border="1" cellpadding="8" cellspacing="0"><!--did this because of suggestive texts-->
      <caption><h3>Recent Health Metrics</h3></caption>
  <thead>
    <tr>
      <th>Metric</th>
      <th>Current Value</th>
      <th>Unit</th>
      <th>Last Updated</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th rowspan="2">Blood Pressure</th>
      <td>120</td>
      <td>Systolic (mmHg)</td>
      <td rowspan="2">2025-10-01, 10:30 AM</td>
    </tr>
    <tr>
      <td>80</td>
      <td>Diastolic (mmHg)</td>
    </tr>
    
    <tr>
      <th>Heart Rate</th>
      <td>72</td>
      <td>bpm</td>
      <td>2025-10-01, 09:00 AM</td>
    </tr>

    <tr>
      <th>Blood Glucose</th>
      <td>95</td>
      <td>mg/dL</td>
      <td>2025-09-30, 08:15 AM</td>
    </tr>

    <tr>
      <th>Weight</th>
      <td>70</td>
      <td>kg</td>
      <td>2025-09-29, 07:45 AM</td>
    </tr>

    <tr>
      <th>Cholesterol</th>
      <td>LDL: 100 / HDL: 55</td>
      <td>mg/dL</td>
      <td>2025-09-25, 11:20 AM</td>
    </tr>
  </tbody>
</table>
  <caption<p>Please consult your healthcare provider for interpretation of these metrics and personalized advice.</p></caption>
<br>

<form>
    <fieldset>
        <legend><h3>Update Personal Information</h3></legend>

        <label for="fullname">Fullname:</label><br>
        <input type="text" id="fullname" name="fullname" size="50"><br><br>
        
        <label for="phone">Phone Number:</label><br>
        <input type="tel" id="phone" name="phone" maxlength="11"><br><br>
        
        <label for="email">Email:</label><br>
        <input type="text" id="email" name="email" size="50"><br><br>

        <label for="allergies">Allergies:</label><br>
        <textarea name="Allergies" rows="4" cols="45"></textarea><br><br>

        <label for="medication">Current Medication:</label><br>
        <textarea name="Current Medication" rows="4" cols="45"></textarea><br><br>

<p>Preferred Communication Method: <input list="preferredmethod" name="preferredmethod">

<datalist id="preferredmethod">
 <option value="Email">
 <option value="Phone Call">
 <option value="Text Message">
</datalist>



<br><br>
        <input type="submit" value="Update Information">
         <input type="reset" value="Reset Form">
    </fieldset>
</form>

    </body>
</html>

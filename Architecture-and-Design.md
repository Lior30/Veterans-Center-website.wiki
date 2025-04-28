## Architecture:

<img src="https://github.com/Lior30/Veterans-Center-website/blob/master/Architecture.png?raw=true" width="700"/>

### Logic Layer Explanation:
**Prevent double booking:**
<br/>
A user cannot register for two activities happening at the same day and time. The system checks for schedule conflicts and blocks overlapping registrations.

**Check activity capacity:**
<br/>
Each activity has a maximum number of participants set by the admin. If the activity is full, new registrations are denied.

**Validate 60+ membership:**
<br/>
Some activities may be restricted to members of the 60+ club. The system verifies whether the user belongs to this group before allowing registration.

**Validate user (name + phone):**
<br/>
When registering for an activity, the system checks if the user already exists by comparing the entered name and phone number with existing users.

**User registration & roles:**
<br/>
New users can be added to the system. Admins can assign roles: general registered user or 60+ club member. Users without a role can be updated accordingly.

**Survey eligibility checks:**
<br/>
Only users who actually attended an activity are allowed to fill out a survey related to it.

**Display notifications:**
<br/>
Notifications are shown to users based on their type (temporary messages, or persistent messages).

**Flyer display timing:**
<br/>
If an activity has a flyer, it is displayed to users for a defined duration.

## Design:
<img src="https://github.com/Lior30/Veterans-Center-website/blob/master/Design.jpeg?raw=true" width="700"/>

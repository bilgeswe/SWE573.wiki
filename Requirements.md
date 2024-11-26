# 1. General Requirements
1.1. The website is a forum specifically designed for identifying mystery objects with physical properties (man-made objects).<br>
1.2. The site must remain domain-specific, avoiding a generic forum structure.<br>
1.3. All data entered must be computational and machine-processable to allow for future analysis.<br>
1.4. Posts must include a mandatory image, a header, and a user-written description.<br>
1.5. Posts must be marked as "**Solved**" or "**Unsolved**" to indicate their status.<br>

# 2. User Account Requirements
2.1. Users must sign up or log in to create posts and access certain features like commenting.<br>
2.2. Users can choose to comment anonymously without logging in; however, site administrators will be able to identify them.<br>
2.3. Profiles are created upon user signup and include:<br>
2.3.1. Required fields: username, email, and preferred name.<br>
2.3.2. Optional fields: profile photo, short bio (up to 200 words), profession, and interests.<br>
2.4. Passwords must meet specified security requirements. An error message should be displayed if a password does not meet these requirements.<br>
2.5. Users can delete their accounts. Posts involved in active discussions cannot be removed.<br>

# 3. Post Requirements
3.1. Posts are publicly viewable but can only be created by logged-in users.<br>
3.2. Each post must include:<br>
3.2.1. A header (mandatory).<br>
3.2.2. At least one image (mandatory).<br>
3.2.3. A description written by the user (mandatory).<br>
3.2.4. Attributes such as material, size, color, texture, location found, and other relevant details.<br>
3.3. Tags are obtained directly from Wikidata. Additionally, defined attributes are automatically converted into tags.<br>
3.4. Users can manually add infinite tags to their posts by choosing from existing tags or creating new ones.<br>
3.5. Posts must follow a chronological order and appear on the homepage after creation.<br>

# 4. Commenting and Interaction Requirements
4.1. Comments are threaded and allow nested replies (Reddit-style).<br>
4.2. Users can ask follow-up questions or provide additional answers within the comments.<br>
4.3. Comments can include tags to enhance searchability.<br>
4.4. Incentives must be provided for quality contributions, such as awarding "Top Contributor" badges based on the relevance and quality of input.<br>

# 5. Search and Filtering Requirements
5.1. A universal search bar must be accessible from every page on the site.<br>
5.2. Searches must support advanced filtering by tags, attributes, dates, and other relevant criteria.<br>
5.3. Posts, attributes, and tags must be fully searchable for easy discovery of content.<br>

# 6. Navigation and User Interface Requirements
6.1. A homepage must display all recent posts in chronological order.<br>
6.2. A feed page is required to organize posts chronologically or by categories.<br>
6.3. After creating a post, the user must be redirected to the homepage.<br>
6.4. A "Categories" page must organize posts by tags and attributes.<br>

# 7. Administrative and Security Requirements
7.1. An administrative panel must provide oversight and moderation tools.<br>
7.2. Admins must have access to monitor anonymous user activity and identify contributors.<br>
7.3. The system must prevent deletion of posts with active discussions or valuable content.<br>

# 8. Additional Functionalities
8.1. Posts must contain fields for unique object attributes, such as material, size, color, texture, location found, and time period.<br>
8.2. Sensory attributes like smell, taste, and texture must be included if applicable.<br>
8.3. Users should be able to mark posts with status tags like "Solved" or "Unsolved".<br>
8.4. Password recovery and logout functionalities must be implemented.
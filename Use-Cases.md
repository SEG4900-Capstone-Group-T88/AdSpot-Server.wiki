# Use Case 1: User Login
Summary: A user account is authenticated and granted access to the system.

Actors: Influencer, Advertiser

Precondition: There is not a user already logged in to the system, user is on the landing page.

Main Sequence:

1. User clicks the "Log In" button
2. User inputs their credentials to the login form
3. User is authenticated and given access to the system
4. User is directed to their account dashboard

Alternate Sequence:

Step 3: If the user credentials provided are invalid, the system form validation will display an error message

# Use Case 2: Influencer Registration
Summary: System will create a new influencer account

Actor: Influencer

Precondition: There is not a user already logged in to the system, user is on the landing page.

Main Sequence:

1. User clicks "Sign up!" button
2. User selects that they are a "Creator"
2. User provides contact information through a form
3. User agrees to the terms and conditions
4. System sends an email verification email
5. After confirming their email, the user is sent to their user profile

Alternate Sequence:

Step 3: If the user email entered is already connected to an account, the system's form validation will display an error message

Step 4: If the user does not agree to the terms and conditions, the system's form validation will display an error message

Step 5: If the user is unable to find the verification email, they will have an option to resend the email

Step 5: If the user is unable to verify their email, the account will not be created

# Use Case 3: Advertiser Registration
Summary: System will create a new advertiser account

Actor: Advertiser

Precondition: There is not a user already logged in to the system, user is on the landing page.

Main Sequence:

1. User clicks "Sign up!" button
2. User selects that they are an "Advertiser"
2. User provides contact information through a form
3. User agrees to the terms and conditions
4. System sends an email verification email
5. After confirming their email, the user is sent to their user profile

Alternate Sequence:

Step 3: If the user email entered is already connected to an account, the system's form validation will display an error message

Step 4: If the user does not agree to the terms and conditions, the system's form validation will display an error message

Step 5: If the user is unable to find the verification email, they will have an option to resend the email

Step 5: If the user is unable to verify their email, the account will not be created

# Use Case 4: Connecting Social Media Accounts
Summary: A user link's their social media accounts to their AdSpot account

Actor: Influencer, Advertiser

Precondition: User is authenticated and on their user profile page

Main Sequence:
1. Within the user profile settings, the user selects the option to link social media accounts
2. User chooses which account to link out of the options: Instagram, Twitter, Facebook, YouTube, or LinkedIn
3. User grants permission for AdSpot to access information from the selected social media account
4. System connects social media account to the user account

Alternate Sequence:

Step 3: User does not grant permission for AdSpot to access information from the selected social media account and the account linking process exits with an error message

# Use Case 5: Influencer Listing Creation
Summary: An influencer user creates a listing to sell advertising space

Actors: Influencer

Precondition: User is authenticated and on their user dashboard page.

Main Sequence:
1. User clicks the "Create Listing" button
2. User selects the "I want to sell space" toggle button
3. User inputs listing information through a form. Information like Account, timeframe, advertisement type (post, live, tweet, etc), and price
4. User selects "Create Listing" button
5. System saves listing

# Use Case 6: Replying to a Listing
Summary: Users browses listings and contact listing creator

Actors: Advertisers

Precondition: User is authenticated and on the browse listings page.

Main Sequence:
1. User browses through both available listings
2. User can filter listings shows based on various categories: Timeframe, Product Industry, Advertisement Type, Price, etc.
3. User selects listing that interests them
4. User messages listing creator through messaging service.
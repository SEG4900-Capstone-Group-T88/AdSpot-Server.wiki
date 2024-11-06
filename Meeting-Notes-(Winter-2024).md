This page will track notes from our meetings with the client throughout the semester.

The client meetings will aim to happen every other week and will provide a chance to update the client on project progress as well as pose any questions that we require input on.

# January 31 Meeting
## Notes
- Add option for more back and forth between creator and advertiser, ability for creator to give feedback and express opinions, communicate different ideas related to the advertisement request
- Add tracking for the purchase transaction

# February 3 Meeting (First TA Meeting)
## Notes 
- Reviewed progress up on backend and database setup until now and future implementation plans of starting UI design and implementation

# February 28 Meeting
## Agenda
- Provide update on progress so far
    - Backend development (Matthew)
        - Add user functionality with option for storing connected social media accounts
        - Get user
    - Exploration work into OAuth
        - Google, Instagram, Facebook
- Next steps
    - Get UI functionalities established
    - Explore deployment options
    - Add test cases
- Any questions

## Notes
- Posed a problem that we wanted input on (How to handle price changes problem)
    - Discussed potential solutions that we had
    - Prof. proposed another solution of using index on the users connected listings
    - Prof. also proposed solution of breaking up listing table into separate information and price table
        - Separate historic prices so that they can be accessed as necessary
    - Maybe scrap the historical price analytics functionality for the moment
        - Could still save some relevant information at a low cost to leave options open for the future 

- Thoughts:
    - Keep information that changes often separate from info that doesn’t changes often
    - Consider which information is going to be queried most often and in what groupings
    - Consider how much repetition you will have between multiple tables in the database
    - Very important to conisider how we are aiming to access/use the database

# March 2 Meeting (Second TA Meeting)
## Notes
- Reviewed current progress of implementing the frontend
- Indicated that we are not having any progress issues so far

# March 20 Meeting
## Agenda
- Demo the UI pages (Demian)
- Outline next steps
    - Bring documentation up to date
    - Prep for class presentation
    - Start process of connecting backend to frontend
        - 3 Main goals over the next 2 weeks:
            - Login from frontend and store active user
            - Influencer add listing
            - Advertiser order listing

## Notes
- Reviewed implemented frontend prototype
- Got feedback on filtering functionality
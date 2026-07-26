# Authentication-Authorization-Service
2/7 Projects to master  backend
Before coding, try to understand what you are building. 

                    USER
                      │
                      ▼
            Email + Password
                      │
                      ▼
                POST /login
                      │
          ┌───────────┴───────────┐
          │                       │
          ▼                       ▼
    Generate Access Token     Generate Refresh Token
       (15 minutes)               (7 days)
              │                       │
              ▼                       ▼
    Return in Response         Set HttpOnly Cookie
              │                       │
              ▼                       ▼
    Frontend keeps in         Browser stores automatically
    Memory
# What stores where
    | Component     | Lives Where                         | Who Can Read It?                                                                 | Purpose                                                             |
    | ------------- | ----------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
    | User Data     | MongoDB                             | Backend                                                                          | Store users                                                         |
    | Password      | MongoDB (hashed)                    | Backend                                                                          | Verify login                                                        |
    | Access Token  | Frontend memory (or secure storage) | Frontend + Backend                                                               | Access protected APIs                                               |
    | Refresh Token | HttpOnly Cookie                     | **Backend only** (browser sends it automatically)                                | Get a new Access Token                                              |
    | Cookie        | Browser                             | Browser manages it automatically; HttpOnly cookies aren't readable by JavaScript | Transport small pieces of data securely                             |
    | Local Storage | Browser                             | JavaScript                                                                       | General client-side storage (not ideal for long-lived auth secrets) |

 # The one sentence to remember

    JWT (Access Token) answers "Who is this user?"
    Refresh Token answers "Can I issue them a new access token without asking them to log in again?"
    Cookies answer "How can the browser securely store and automatically send data?"
    Local Storage answers "Where can the frontend save data that JavaScript needs to access?"

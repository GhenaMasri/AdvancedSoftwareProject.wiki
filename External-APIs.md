  we used external APIs to support our application, we used the following APIs:
  
  - the first API makes a login to LinkedIn 
  - the second one is for sending emails to the employees to let them know that they were accepted to the interview 
  - the third API can search for a job in LinkedIn and indeed without logging in depending on a specific keyword (reference for the job) and location, 
    then it returns the results (jobs) in a list.
  
  In addition to these external APIs we used the following functions:

  1- Function: loadSavedCredentialsIfExist()

  Description:
  This function loads saved credentials from the file specified by TOKEN_PATH if the file exists. It reads the file, parses the content as JSON, and 
  creates a Google Auth client using the credentials.

  Return Value: 
  The function returns a Google Auth client if saved credentials exist, or null if the file does not exist or an error occurs.

  2- Function: saveCredentials(client)

  Description: 
  This function saves the credentials of the authenticated client to a file specified by TOKEN_PATH. It reads the content of the CREDENTIALS_PATH file, 
  parses it as JSON, retrieves the necessary keys, and constructs a payload containing the client ID, client secret, and refresh token. The payload is 
  then written to the TOKEN_PATH file.

  Parameters:
  - client: The authenticated Google Auth client.

  Return Value: 
  The function does not return any value.

  3- Function: authorize()

  Description: 
  This function authorizes the application to access the Gmail API. It first attempts to load saved credentials using loadSavedCredentialsIfExist(). If 
  saved credentials exist, the function returns the Google Auth client. Otherwise, it prompts the user to authenticate by calling authenticate() from the 
  @google-cloud/local-auth package. Upon successful authentication, the client credentials are saved using saveCredentials(), and the client is returned.

  Return Value: 
  The function returns a Google Auth client.

  4- Function: sendEmails(recipients)

  Description:
  This function sends emails to the specified recipients using the Gmail API. It calls authorize() to obtain the authenticated Google Auth client. Then, 
  it iterates over each recipient and creates a raw email using createRawEmail(). The raw email is sent using the gmail.users.messages.send() method from 
  the Gmail API.

  Parameters:
  recipients (array): An array of recipient email addresses.

  Return Value: The function does not return any value.

  5- Function: createRawEmail(recipient)

  Description: 
  This function creates a raw email content to be sent. It constructs an array of email lines, including the recipient, content type, MIME version, 
  subject, and body. The lines are joined with line breaks, encoded as base64, and returned as the raw email content.

  Parameters:
  recipient (string): The email address of the recipient.

  Return Value: 
  The function returns the raw email content as a base64-encoded string.

  6- Exported Function: sendEmails

  Description: 
  This function is exported as a module to be used in other parts of the code. It provides a simplified interface for sending emails by calling the 
  sendEmails(recipients) function.

  Parameters:
  recipients (array): An array of recipient email addresses.

  Return Value: 
  The function does not return any value.

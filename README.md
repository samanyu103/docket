When your email becomes public, anyone can send you emails whether important or spam.
This clutters your inbox making it difficult to focus on important emails.
We introduce docket, where your docket email is public however only trusted user's emails can reach you.
Those and the ones we consider important. the remaining just bounce.
We'll need to implement a wrapper around the SMTP for this.
we'll need to instrument the function which pushes mails to the inbox.
We'll need a filter for filtering out emails from trusted users.
for others we'll need a sentiment analysis to determine whether that email is important or not.
further more for emails with attachments which may take a long time to process, so we'll need to spawn a thread.

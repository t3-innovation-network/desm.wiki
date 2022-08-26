To start using the application, an administrator will have to [add the user](https://github.com/t3-innovation-network/desm/wiki/Adding-a-user) to the appropriate DSO using the configuration dashboard.
When this process is complete, the user will receive a welcome email like the one shown below:

## Welcome email  

<kbd>![Welcome email](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609272462/t3-desm/welcome-email_wucjjk.png)</kbd>

If the user clicks in the Sign In button, he/she will be directed to the password reset screen to complete the account activation.

## Password Reset

<kbd>![Forgot password screen](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609273169/t3-desm/forgot-password-screen_dmnay8.png)</kbd>

When the user fills the input with the correct email, it will receive an email with instructions on how to
reset its password. The email looks like the image below:

## Forgot Password Email

<kbd>![Forgot password email](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609272462/t3-desm/forgot-password-email_sio9bw.png)</kbd>
 
After clicking in the reset password link inside the email, the user is redirected to the reset password screen
with a secret token (managed under the hood by the application to ensure the user that the only person that can
reset its password is someone with access to its email).

## Reset Password Screen

<kbd>![Reset password screen](https://res.cloudinary.com/ricardo-gamarra/image/upload/v1609273339/t3-desm/reset-password-screen_woyn9y.png)</kbd>

In the reset password screen, the user is able to selected a new password. This password is validated to be strong
using an entropy based algorithm. It means that the password is acceptable when it passes a determined number in
deductibility measure. The combination of lowercase, uppercase characters, numbers and symbols, plus a minimum
length of 8 characters can help building a strong password.

Now the user is able to access the DESM tool using the email and the new generated password.
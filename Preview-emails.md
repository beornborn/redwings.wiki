## To preview an email:
1. fire up Rails console
2. get a User instance like this `@user=User.find_by(email: "m.b.kachanov@gmail.com")`
3. call needed mailer's action like this `UserMailer.reset_password_email(@user).deliver_now`
4. go to http://localhost:3000/devel/emails to see all development emails you sent.
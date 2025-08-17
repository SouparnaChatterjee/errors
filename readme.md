Bug 1: Inside UserProfile, user was not defined in that scope.
Fixed by changing it to props.user.name and props.user.email.

Bug 2: In App, intially used <UserProfile /> without passing the user prop.
Fixed by changing it to <UserProfile user={user} />.

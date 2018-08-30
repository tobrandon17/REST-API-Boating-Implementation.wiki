1: All operations on Boats and Slips
# * Add
## All newly created boats should start "At sea"
## All newly created slips should be empty
# * Delete
## Deleting a ship should empty the slip the boat was previously in
## The behavior of the history of deleted boats (in the extra credit option) is undefined
## Deleting a pier a boat is currently in should set that boat to be "At sea"
# * Modify
# * Replace
# * View
2: Setting a boat to be "At sea"
# * This should cause the previously occupied slip to become empty
# * If you are doing the extra credit portion, this should cause the ship departure to be added to the slip history
# * Setting the ship to be "At sea" and updating the slip status should happen via a single API call
3: Managing a boat arrival
# * A ship should be able to arrive and be assigned a slip
# * If the slip is occupied the server should return an Error 403 Forbidden message
# * This will require knowing the slip, date of arrival and boat

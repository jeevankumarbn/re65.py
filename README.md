my_fav = set(("Mango", "Grapes", "Blueberry", "Dragon Fruit"))
friend_fav = set(("Apple", "Kiwi", "Papaya", "Dragon Fruit"))

print(my_fav | friend_fav)
print(my_fav & friend_fav)
print(my_fav - friend_fav)

my_fav.add("Star Fruit")
my_fav.remove("Mango") #if item is not there then program would crash.
my_fav.discard("Jack Fruit") #using discard method we can get solution wthout any error.(No crash program due non existance item.)


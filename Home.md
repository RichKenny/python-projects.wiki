print '\n First Python project - A Palindrome checker\n'

def palidrome():

    print "Enter the word you want flipped around and tested"

    word = raw_input("... ")

    if word == word[::-1]:
        print 'Yup, thats a bingo!'
    else:
        print 'Nope, try another'

    again = raw_input("Check Another (y/n)?")

    if again.lower().startswith("y"):
        palidrome()
    else:
        print "Bye now!"

palidrome()

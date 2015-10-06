# Java.util package:

                  This package contains the collection of framework, classes, 
                  event models, objects and facilities like time etc.

There are many classes in Java.util package. Some are described below:

1. Dictionary
2. Linked List
3. Stack
4. Timer
5. TreeSet
6. Vector
7. BitSet
8. Currency
9. Formatter
10. Locale

 Brief detail of Locale (A class of Java.util Package)

# Locale:
       It is a class of java.util package which represents specific political,
 geographical or enviromental or cultural region.
           > An operation that requires a locale to perform its working and tasks
 is called locale_Sensitive and it uses the locale to perform information for the users.
           > Locale is a mechanism for identifying objects not a container for the 
objects themselves.

# Declaration:
            
            public final class Locale
              extends object
            Implements Cloneable, serialization

#  Class Methods:
    
         1. Object clone():
                          
This method overrides Cloneable.

         2. bolean equals(Object obj):
                                      
 This method returns true if this locale is equal to 
 another object.

        3.
 static Locale[] getAvailableLocale():
                                            
    This method returns an array of all installed locales.

        4.
 String getCountry():
                             
  This method returns the country code for this locale, which will either
 be empty string or an uppercase ISO 3166 2_letter code.

        5.
 statis Locale getDefault():
                                     
  This method gets the current value of of the default locale for this
instance of the java virtual machine.

        6.
 String getDisplayCountry():
                                     
  This method returns a name for the locale's country that is appropriate
for display to the users.

        7.
 String getDisplaylanguage():
                               
        This method returns a name for the locale's language that is appropriate for display to the users.

        8.
 String getLanguage():
                                 
This method returns the language code for this locale, which willeither be the empty stringor a lowercase ISO639 code.

        9.
 String getVariant():
                                
 This method returns the variant code for this locale.

       10.
 String toString():
                                 
This method is the getter for the programmatic name of the entire locale, with the Language, Country and Variant separated by underbars.
                          
                             

                  

# Mobile Programming-ICP9

***

# Task: Build an app to order a Pizza

I have designed an android application using Kotlin where the user orders a pizza with customized toppings.


On the main activity of the application, the user can enter the contact details and select desired toppings.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP9/app/src/main/res/drawable/ss1.png)

If the user enters invalid data or no data, an alert dialogue will be displayed.


![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP9/app/src/main/res/drawable/ss2.png)


```
val name: String = nameInput?.text.toString()
        val phone: String = numberInput?.text.toString()

        var errorMessage = "You need to fill all details to continue:\n"
        if (name.isEmpty()) {
            errorMessage += "• Name\n"
        }

        if (phone.isEmpty()) {
            errorMessage += "• Phone Number\n"
        }

```

I have also validated the phone number using Kotlin Patterns.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP9/app/src/main/res/drawable/ss6.png)

```
val phoneValid = if (phone.isNotEmpty()) {
            Patterns.PHONE.matcher(phone).matches()
        } else true

        if (!phoneValid) {
            errorMessage += "• Valid Phone Number\n"
        }
```

Quantity is set to a minimum of 1 and a maximum of 5. Otherwise, a toat message is displayed to inform the user.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP9/app/src/main/res/drawable/ss3.png)

Toppings can be selected by clicking on the topping images and can be unselected by clicking on the checked image again. Similarly, additional toppings can be selected from the checkboxes.

```
jalapenoChecked?.setOnClickListener {
            isJalapenoClicked = if (!isJalapenoClicked) {
                jalapenoChecked?.setImageResource(R.drawable.jalapenoselected)
                true
            } else {
                jalapenoChecked?.setImageResource(R.drawable.jalapeno)
                false
            }
        }
        
```
```
if (cheeseChecked?.isChecked!!) {
            selectedIngredients += " Cheese\n"
        }
```

I have used the spinner to select the country code for the phone number.

```
val arrayList = ArrayList<String>()
        arrayList.add("+1")
        arrayList.add("+91")
        val arrayAdapter = ArrayAdapter(this, android.R.layout.simple_spinner_item, arrayList)
        arrayAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        spinner?.adapter = arrayAdapter
    }
```
![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP9/app/src/main/res/drawable/ss7.png)


Once the customization is over, the user can view the order summary by clicking on the summary button. Now order activity is routed to the Summary activity. Data entered or selected by the user in the Order activity are bundled and sent to the summary activity. In this Summary activity, the bundle is opened and the data is retrieved to display.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP9/app/src/main/res/drawable/ss4.png)

```
  val routeSummary = Intent(this, SummaryActivity::class.java)
                val bundle = Bundle()
                bundle.putString("NAME", name)
                bundle.putString("INGREDIENTS", ingredientText)
                bundle.putString("TOTALPRICE", totalPrice)
                bundle.putString("QUANTITY", quantity.toString())
                routeSummary.putExtras(bundle)
                startActivity(routeSummary)
            
```


Users can verify the order and check the price for the customized pizza. To place the order, the user can click on the "Go To Order" button to route back to the order activity.

```
val perPizza = 10
val eachPizzaPrice = perPizza + pricePerTopping
        val totalPrice: Int = quantity * eachPizzaPrice
        val tax = .095
        val gratuity = 0.18
        val taxAdded = totalPrice + (totalPrice * tax) + (totalPrice * gratuity)
        return "Pizza Price : $ $eachPizzaPrice \n" +
                "Quantity : $quantity \n " +
                "Tax : 9.5% \n" +
                "Gratuity : 18% \n" +
                "Total Price : $ ${String.format("%.2f",taxAdded)}"
   ```
```
if (isJalapenoClicked) {
            pricePerTopping++
        }
```

When a user clicks on the "Order Now" button, the user will be routed to an available email application in the mobile with an already composed email ready to be sent to the restaurant's email id. 

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP9/app/src/main/res/drawable/ss5.png)


```
val isInputAllCorrect = isValidInput()
            if (!isInputAllCorrect) {
                val errorMessage = getErrorMessage()
                showUserDialog(errorMessage)
            } else {
                val body: String = frameEmailBody()
                val subject: String = frameEmailSubject()

                val send = Intent(Intent.ACTION_SENDTO)
                val uriText = "mailto:" + Uri.encode("order@pizzeria.com") +
                        "?subject=" + Uri.encode(subject) +
                        "&body=" + Uri.encode(body)
                val uri = Uri.parse(uriText)

                send.data = uri
                startActivity(Intent.createChooser(send, "Send mail..."))
            }
        }
```
```
  private fun frameEmailBody(): String {
        val name: String = nameInput?.text.toString()
        val phone: String = numberInput?.text.toString()
        val countryCode: String = spinner?.selectedItem.toString()
        val selectedIngredients: String = getIngredientsText()

        return "Hey $name, \n " +
                "Your order will be  successfully placed. \n\n" +
                "Summary of your order is mentioned below. \n " +
                "Quantity: $quantity \n " +
                "\n $selectedIngredients \n\n" +
                "Your Cost: ${priceCalculator()} \n " +
                "We will send a text message on $countryCode-$phone \n\n" +
                "Thank you! Enjoy your Pizza hot!"
    }
```



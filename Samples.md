TODO... This page should talk about the samples that are run (the integration tests) when the SDK is built, or that can be run by a separate command (e.g. `phpunit --configuration phpunit.xml`)

Basic Connectivity Tests
------------------------

### 1. Mode Q call with one cart item. 
* One rule triggered, 
* approval status of `REVIEW` is returned

```cs
public void RisQOneItemRequiredFieldsOneRuleReview()
{
	// create inquiry	
    Inquiry inquiry = TestHelper.CreateInquiry(PTOK, out _sid, out _orderNum);

    // set CART with one item
    var cart = new ArrayList();
    cart.Add(new CartItem("SPORTING_GOODS", "SG999999", "3000 CANDLEPOWER PLASMA FLASHLIGHT", 
                            2, 68990));
    inquiry.SetCart(cart);

	//get response
    Response response = inquiry.GetResponse();

    var errors = response.GetErrors();
    Assert.IsTrue(errors.Count == 0, String.Join(Environment.NewLine, errors, 
                                            "There are errors in response!"));

    var auto = response.GetAuto();
    Assert.IsTrue("R".Equals(auto), "Inquiry failed!  Approval Status is not equal to R");

    var warnings = response.GetWarnings();
    Assert.IsTrue(warnings.Count == 0, String.Join(Environment.NewLine, warnings, 
                                            "There are warnings in response!"));

    var sid = response.GetSessionId();
    Assert.IsTrue(_sid.Equals(sid), "Inquiry failed! Wrong session ID");

    var orderNum = response.GetOrderNumber();
    Assert.IsTrue(_orderNum.Equals(orderNum), "Inquiry failed! Wrong order number.");

    var rulesTrigg = response.GetRulesTriggered();
    Assert.IsTrue(rulesTrigg.Count == 1, "Inquiry failed! RULES TRIGGERED is not 1");
}

```

### 2. Mode Q call with multiple items in cart.
* two rules triggered,
* an optional fields included,
* approval status of `DECLINED` is returned

```cs
public void RisQMultiCartItemsTwoOptionalFieldsTwoRulesDecline()
{
    Inquiry inquiry = TestHelper.CreateInquiry(PTOK, out _sid, out _orderNum);

    inquiry.SetUserAgent(TestHelper.UAGT);
    inquiry.SetTotal(123456789); 

    // set CART with one item
    var cart = new ArrayList();
    cart.Add(new CartItem("cart item 0 type", "cart item 0", "cart item 0 description", 
                            10, 1000));
    cart.Add(new CartItem("cart item 1 type", "cart item 1", "cart item 1 description", 
                            11, 1001));
    cart.Add(new CartItem("cart item 2 type", "cart item 2", "cart item 2 description", 
                            12, 1002));
    inquiry.SetCart(cart);

    //SET Customer User-Agent HTTP header UAGT
    Response response = inquiry.GetResponse();
    // optional getter
    var errors = response.GetErrors();
    Assert.IsTrue(errors.Count == 0, String.Join(Environment.NewLine, errors, 
                                    "There are errors in response!"));

    var auto = response.GetAuto();
    Assert.IsTrue("D".Equals(auto), "Inquiry failed! Approval Status is not equal to D");

    var warnings = response.GetWarnings();
    Assert.IsTrue(warnings.Count == 0, String.Join(Environment.NewLine, warnings, 
                                    "There are warnings in response!"));

    var rulesTrigg = response.GetRulesTriggered();
    Assert.IsTrue(rulesTrigg.Count == 2, "Inquiry failed! RULES TRIGGERED is not 2");
}

```

## Next Step
* [[Adding Configuration | Adding-Configuration ]]
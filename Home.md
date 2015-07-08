```diff
diff --git a/src/Presentation/Nop.Web/Controllers/ShoppingCartController.cs b/src/Presentation/Nop.Web/Controllers/ShoppingCartController.cs
index d2102a4..80cd534 100644
--- a/src/Presentation/Nop.Web/Controllers/ShoppingCartController.cs
+++ b/src/Presentation/Nop.Web/Controllers/ShoppingCartController.cs
@@ -872,10 +872,11 @@ namespace Nop.Web.Controllers
         }
 
         [NonAction]
-        protected virtual OrderTotalsModel PrepareOrderTotalsModel(IList<ShoppingCartItem> cart, bool isEditable)
+        protected virtual OrderTotalsModel PrepareOrderTotalsModel(IList<ShoppingCartItem> cart, bool isEditable, string minOrderSubtotalWarning)
         {
             var model = new OrderTotalsModel();
             model.IsEditable = isEditable;
+            model.MinOrderSubtotalWarning = minOrderSubtotalWarning;
 
             if (cart.Count > 0)
             {
@@ -2289,13 +2290,13 @@ namespace Nop.Web.Controllers
         }
 
         [ChildActionOnly]
-        public ActionResult OrderTotals(bool isEditable)
+        public ActionResult OrderTotals(bool isEditable, string minOrderSubtotalWarning)
         {
             var cart = _workContext.CurrentCustomer.ShoppingCartItems
                 .Where(sci => sci.ShoppingCartType == ShoppingCartType.ShoppingCart)
                 .LimitPerStore(_storeContext.CurrentStore.Id)
                 .ToList();
-            var model = PrepareOrderTotalsModel(cart, isEditable);
+            var model = PrepareOrderTotalsModel(cart, isEditable, minOrderSubtotalWarning);
             return PartialView(model);
         }
 
diff --git a/src/Presentation/Nop.Web/Models/ShoppingCart/OrderTotalsModel.cs b/src/Presentation/Nop.Web/Models/ShoppingCart/OrderTotalsModel.cs
index 8b93dbd..a91e968 100644
--- a/src/Presentation/Nop.Web/Models/ShoppingCart/OrderTotalsModel.cs
+++ b/src/Presentation/Nop.Web/Models/ShoppingCart/OrderTotalsModel.cs
@@ -40,6 +40,8 @@ namespace Nop.Web.Models.ShoppingCart
 
         public string OrderTotal { get; set; }
 
+        public string MinOrderSubtotalWarning { get; set; }
+
         #region Nested classes
 
         public partial class TaxRate: BaseNopModel
diff --git a/src/Presentation/Nop.Web/Views/ShoppingCart/OrderSummary.cshtml b/src/Presentation/Nop.Web/Views/ShoppingCart/OrderSummary.cshtml
index b208443..64af929 100644
--- a/src/Presentation/Nop.Web/Views/ShoppingCart/OrderSummary.cshtml
+++ b/src/Presentation/Nop.Web/Views/ShoppingCart/OrderSummary.cshtml
@@ -218,7 +218,7 @@
                </div>
            }
            <div class="totals">
-               @Html.Action("OrderTotals", "ShoppingCart", new { isEditable = Model.IsEditable })
+               @Html.Action("OrderTotals", "ShoppingCart", new { isEditable = Model.IsEditable, minOrderSubtotalWarning = Model.MinOrderSubtotalWarning })
                @if (Model.IsEditable)
                {
                    if (!String.IsNullOrEmpty(Model.MinOrderSubtotalWarning))

```

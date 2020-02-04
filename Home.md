http://el.ubermath.vn/course/view.php?id=32

Username: s-673031

Password: 123@123

http://66e1c394.ngrok.io/wordpress/wp1/?shop_question=january-14-2020&type=spell

/Users/thuyluu/Work/flutterproj/tn/mobile_tn/model_per_view

96a42b5

ui/checkout/AlePay.
ui/co_shipping_x/co_shipping_

Normal merge conflict for 'model_per_view/ios/Flutter/flutter_export_environment.sh':
  {local}: modified file
  {remote}: modified file
4 files to edit

Normal merge conflict for 'model_per_view/lib/main.dart':
  {local}: modified file
  {remote}: modified file
4 files to edit

Normal merge conflict for 'model_per_view/lib/scoped_models/co_shipping_view_model.dart':
  {local}: modified file
  {remote}: modified file
4 files to edit

Normal merge conflict for 'model_per_view/lib/ui/views/cart/AlepayWebView.dart':
  {local}: modified file
  {remote}: modified file
4 files to edit

Deleted merge conflict for 'model_per_view/lib/utils/permission/LocationUtility.dart':



index 876dd750f..34592c821 100755
--- a/packages/flutter_tools/bin/xcode_backend.sh
+++ b/packages/flutter_tools/bin/xcode_backend.sh
@@ -141,11 +141,11 @@ BuildApp() {
     mkdir "${derived_dir}/engine"
     RunCommand cp -r -- "${flutter_podspec}" "${derived_dir}/engine"
     RunCommand cp -r -- "${flutter_framework}" "${derived_dir}/engine"
-    RunCommand find "${derived_dir}/engine/Flutter.framework" -type f -exec chmod a-w "{}" \;
+    RunCommand find "${derived_dir}/engine/Flutter.framework" -type f -iname '.h' -exec chmod a-w "{}" \;
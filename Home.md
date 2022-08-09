[``<!DOCTYPE html>
<html>
<head>
<script src="https://cdn.tiny.cloud/1/3tg6t58ksek73bv5fo5u82feh5lca9vk5loovest9uhjvu24/tinymce/5-stable/tinymce.min.js"></script>
<script>
tinymce.init({
  selector: 'textarea#full-featured-non-premium',
  plugins: 'lineheight preview importcss searchreplace autolink autosave save directionality code fullscreen link codesample table pagebreak nonbreaking anchor advlist lists wordcount help charmap',

  menubar: 'file edit view',
  toolbar: 'code | formatselect | lineheight | undo redo | bold italic underline strikethrough | fontfamily fontsize blocks | alignleft aligncenter alignright alignjustify | outdent indent |  numlist bullist | fullscreen | link ',
  toolbar_sticky: true,
  autosave_ask_before_unload: true,
  autosave_interval: "30s",
  autosave_prefix: "{path}{query}-{id}-",
  autosave_restore_when_empty: false,
  autosave_retention: "2m",
lineheight_formats: "1em 1.5em 2em",
  content_css: '//www.tiny.cloud/css/codepen.min.css',

  height: 600,
  toolbar_mode: 'sliding',
  contextmenu: "link table",
	style_formats: [{title: 'BlueLink (Default)', selector: 'a', classes: 'bluelink'}],
	link_class_list: [{title:'BlueLink (Default)', value:'bluelink'}]


 });
</script>
</head>
<body>
<style>
a {color:blue;}
</style>
<textarea id="full-featured-non-premium">
</textarea>
</body>
</html>

](https://github.com/onebrady/grip6.wiki.git)
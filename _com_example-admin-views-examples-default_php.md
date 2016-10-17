```PHP
defined('_JEXEC') or die;
?>
<form id="adminForm" name="adminForm" class="adminForm" method="POST">
<?php
/** @var \Joomplace\Library\JooYii\View  $this */
if($this->items){
$this->display('_table');
}
?>
    <input type="hidden" name="option" value="com_example">
    <input type="hidden" name="controller" value="examples">
    <input type="hidden" name="task" value="index">
    <input type="hidden" name="boxchecked" value="">
</form>
```
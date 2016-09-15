```PHP
/** @var \Joomplace\Library\JooYii\View  $this */
$rows = $this->items;
$columns = $rows[0]->getColumns();
/** @var \JPagination $pagination */
$pagination = $this->pagination;
?>
<table class="table table-bordered table-striped">
  <thead>
    <tr>
      <th width="1%" class="nowrap center hidden-phone">
        <?php echo JHtml::_('searchtools.sort', '', 'ordering', 'ASC', 'ordering', null, 'asc', 'JGRID_HEADING_ORDERING', 'icon-menu-2'); ?>
      </th>
      <th width="1%" class="center">
        <?php echo JHtml::_('grid.checkall'); ?>
      </th>
      <?php
      foreach ($columns as $column){
        ?>
        <th>
        <?php
          echo JText::_('TABLE_LIST_HEAD_'.strtoupper($column));
        ?>
        </th>
        <?php
      }
      ?>
      </tr>
  </thead>
  <tbody>
  <?php
  foreach ($rows as $row){
    /** @var \Joomplace\Testimonials\Admin\Model\Testimonials  $row */
    ?>
    <tr>
      <td class="order nowrap center hidden-phone">
        <span class="sortable-handler">
          <span class="icon-menu"></span>
        </span>
        <input type="text" style="display:none" name="order[]" size="5" value="<?php echo $row->ordering; ?>" class="width-20 text-area-order " />
      </td>
      <td class="center">
        <?php echo JHtml::_('grid.id', $row->id, $row->id); ?>
      </td>
      <?php
      foreach ($columns as $column){
        ?>
        <td>
        <?php
          echo $row->renderListControl($column);
        ?>
        </td>
        <?php
      }
      ?>
      </tr>
    <?php
  }
  ?>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="2">
        <?php echo $pagination->getLimitBox(); ?>
      </td>
      <td class="text-right" colspan="<?php echo count($columns); ?>">
        <?php echo $pagination->getListFooter(); ?>
      </td>
    </tr>
  </tfoot>
</table>
```
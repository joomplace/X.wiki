```PHP
namespace Joomplace\Example\Admin\Model;

use Joomplace\Library\JooYii\Model as Model;

defined('_JEXEC') or die;

class Examples extends Model
{
    protected $_table = '#__examples';
    protected $_primary_key = 'id';
    protected $_field_defenitions = array(
      'id' => array(
        'mysql_type' => 'int(10) unsigned',
        'type' => 'hidden',
        'filter' => 'integer',
        'group' => '',
        'fieldset' => 'basic',
        'class' => '',
        'read_only' => null,
        'nullable' => false,
        'default' => null,
        'extra' => 'auto_increment',
      ),
      'asset_id' => array(
        'mysql_type' => 'int(10) unsigned',
        'type' => 'hidden',
        'filter' => 'unset',
        'group' => '',
        'fieldset' => 'basic',
        'class' => '',
        'read_only' => null,
        'nullable' => false,
        'default' => 0,
      ),
      'text' => array(
        'mysql_type' => 'text',
        'type' => 'editor',
        'filter' => 'safehtml',
        'group' => '',
        'fieldset' => 'basic',
        'class' => '',
        'read_only' => null,
        'nullable' => false,
        'default' => null,
        'required' => true,
      ),
      'published' => array(
        'mysql_type' => 'int(1) unsigned',
        'type' => 'radio',
        'class' => 'btn-group',
        'nullable' => false,
        'default' => 0,
        'option' => array(
          0 => 'Unpublished',
          1 => 'Published',
        )
      ),
      'user_id' => array(
        'mysql_type' => 'int(10) unsigned',
        'type' => 'user',
        'group' => '',
        'fieldset' => 'basic',
        'class' => '',
        'read_only' => null,
        'nullable' => false,
        'default' => 0,
      ),
      'ordering' => array(
        'mysql_type' => 'int(10) unsigned',
        'type' => 'hidden',
        'read_only' => null,
        'nullable' => false,
        'default' => 1,
      ),
  );
}
```
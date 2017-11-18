### Forward:
 
Tempest Tools Moat uses the Tempest Tools ArrayHelper to handle it’s templating. Please see the documentation here for more details:
 
[tempest-tools-common](https://github.com/tempestwf/tempest-tools-common/wiki)
 
The goal of the project is to allow you place simple templates on your routes to check if the current user has permission to access that route. Permissions are stored in the database and attached to Users and Roles (ALA: laravel-doctrine/acl standard functionality -- though the current version of Moat is no longer dependant on laravel-doctrine/acl).
 
A knowledge of laravel-doctrine/acl is expected by readers of this documentation.
 
## Sample Usage
 
A sample route looks like this:
```
$api->version(
	'V1',
	[
		'middleware' => ['api.auth', 'basic.extractor', 'acl'],
		'provider'   => 'V1',
		'permissions' => [ArrayExpressionBuilder::template(PermissionsTemplatesConstants::URI_AND_REQUEST_METHOD)]
	],
	function () use ($api)
	{
		$api->get('auth/me', 'App\API\V1\Controllers\UserController@me');
	}
);
```
The PermissionsTemplate referenced will automatically evaluate to: auth/me:GET
 
This is a permission which I have stored in the database and associated with a role which I have applied to my user.
 
## Templates
 
You may make your own templates (using the Tempest Tools ArrayHelper), but the package comes with the following templates already available for use.

The templates use string paths to the information that is extracted into an ArrayHelper by the [Laravel-Request-Extractor](https://github.com/tempestwf/tempest-tools-common/wiki/Laravel-Request-Extractor-Documentation)

For instance this template: "PermissionsTemplatesConstants::URI_AND_REQUEST_METHOD" evalulates to: "auth/me:GET"

 ```
use TempestTools\Common\Laravel\Utility\Extractor;
class PermissionsTemplates{
    /**
     * URI of the request
     */
    const URI = '{{:' . CommonArrayObjectKeyConstants::FRAMEWORK_KEY_NAME . ':route:uri}}';
    /**
     * URI of the request adding a slash at the front. Dingo with Laravel proves unreliable as to whether or not a proceeding slash is added it to the URIs it detects from the request. This template lets you compensate for that unreliability
     */
    const URI_FORCE_FIRST_SLASH = '/{{:' . CommonArrayObjectKeyConstants::FRAMEWORK_KEY_NAME . ':route:uri}}';
    /**
     * URI of the request with a ':' method of the request appended to it
     */
    const URI_AND_REQUEST_METHOD = '{{:' . CommonArrayObjectKeyConstants::FRAMEWORK_KEY_NAME . ':route:uri}}:{{:' . CommonArrayObjectKeyConstants::FRAMEWORK_KEY_NAME . ':request:method}}';
    /**
     * The controller action of the request
     */
    const ACTION_NAME = '{{:' . CommonArrayObjectKeyConstants::FRAMEWORK_KEY_NAME . ':route:actionName}}';
    /**
     * The controller action of the request with a ':' method of the request appended to it
     */
    const ACTION_NAME_AND_REQUEST_METHOD = '{{:' . CommonArrayObjectKeyConstants::FRAMEWORK_KEY_NAME . ':route:actionName}}:{{:' . CommonArrayObjectKeyConstants::FRAMEWORK_KEY_NAME . ':request:method}}';
    /**
     * The domain name of the request
     */
    const DOMAIN = '{{:' . CommonArrayObjectKeyConstants::FRAMEWORK_KEY_NAME . ':route:domain}}';
    /**
     * Environment name of the application
     */
    const ENVIRONMENT = '{{:' . CommonArrayObjectKeyConstants::FRAMEWORK_KEY_NAME . ':environment}}';
}
```
## Using the provided functionality to check permissions outside of the middleware:
 
To check permissions for a user or a role outside of the middleware please see the following:
 
On a repo use the HasPermissionsQueryTrait:
 ```
**
* A method that checks if the current entity the trait is applied to has permissions that match the names passed
*
* @param HasId $entity
* @param  array $names
* @param  bool $requireAll
* @return bool
* @throws \RuntimeException
*/
public function hasPermissionTo(HasId $entity, array $names, bool $requireAll = false) : bool
 ```
 
On an entity use the HasPermissionsOptimizedTrait:

 ```
/**
* A method that checks if the current entity the trait is applied to has permissions that match the names passed
*
* @param  array $names
* @param  bool $requireAll
* @return bool
* @throws \RuntimeException
* @internal param Entity $entity
*/
public function hasPermissionTo($names, $requireAll = false) : bool
 ```
 
Please reference the code for additional documentation in the doc blocks.

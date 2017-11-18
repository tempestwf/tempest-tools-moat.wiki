### Forward:
 
Tempest Tools Moat uses the Tempest Tools ArrayHelper to handle it’s templating. Please see the documentation here for more details:
 
[tempest-tools-common](https://github.com/tempestwf/tempest-tools-common/wiki)
 
The goal of the project is to allow you place simple templates on your routes to check if the current user has permission to access that route. Permissions are stored in the database and attached to Users and Roles.

## Setting up your Entities

The Skeleton application comes with all the common Entities configured for you.

[tempest-tools-common](https://github.com/tempestwf/tempest-tools-common)

To allow a have an entity be able to have Roles and Permissions assigned to it must implement these contracts: "HasRolesContract" and "HasPermissionsContract" respectively.

The "HasPermissionsOptimizedTrait" will add the ability for the Middleware to check if the Entity has permission to take certain actions.

Here is a sample User Entity from the Skeleton. In this example, you can see that Permissions can be applied directly to our user Entity, or permissions can be applied to a Role Entity and will be applied to the User entity if that user is assigned those Roles.

```
<?php

namespace App\API\V1\Entities;

use App\Entities\Traits\Deletable;
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping AS ORM;
use TempestTools\Moat\Contracts\HasRolesContract;
use TempestTools\Moat\Contracts\HasIdContract;
use TempestTools\Moat\Entity\HasPermissionsOptimizedTrait;
use TempestTools\Common\Constants\CommonArrayObjectKeyConstants;
use TempestTools\Common\Contracts\ExtractableContract;
use TempestTools\Common\Utility\ExtractorOptionsTrait;
use Illuminate\Contracts\Auth\Authenticatable as AuthenticatableContract;
use App\Entities\Traits\Authenticatable;
use TempestTools\Scribe\Laravel\Doctrine\EntityAbstract;
use TempestTools\Moat\Contracts\HasPermissionsContract;

/** @noinspection LongInheritanceChainInspection */

/**
 * @ORM\Entity(repositoryClass="App\API\V1\Repositories\UserRepository")
 * @ORM\Table(name="users")
 * @ORM\HasLifecycleCallbacks
 */
class User extends EntityAbstract implements HasRolesContract, HasPermissionsContract, HasIdContract, ExtractableContract, AuthenticatableContract
{
    use Authenticatable, HasPermissionsOptimizedTrait, Deletable, ExtractorOptionsTrait;
	
	/**
	 * @ORM\Column(type="string", nullable=true, name="name")
	 * @var string $name
	 */
	protected $name;

    /**
     * @ORM\Column(type="string", nullable=true, name="address")
     * @var string $name
     */
    protected $address;

	/**
	 * @ORM\Column(type="string", nullable=true, name="job")
	 * @var string $job
	 */
	protected $job;

	/**
	 * @ORM\ManyToMany(targetEntity="App\API\V1\Entities\Permission", mappedBy="users", cascade={"persist"}, fetch="EXTRA_LAZY")
	 */
	private $permissions;

	/**
	 * @ORM\ManyToMany(targetEntity="App\API\V1\Entities\Role", mappedBy="users", cascade={"persist"}, fetch="EXTRA_LAZY")
	 */
	private $roles;


    /**
     * @ORM\Id
     * @ORM\GeneratedValue(strategy="AUTO")
     * @ORM\Column(type="integer", name="id")
     * @var int $id
     */
    public $id;

    /**
     * User constructor.
     */
    public function __construct()
    {
        $this->roles = new ArrayCollection();
        $this->permissions = new ArrayCollection();
        parent::__construct();
    }

    /**
     * @return int
     */
    public function getId():?int
    {
        return $this->id;
    }

    /**
     * @param int $id
     *
     * @return User
     */
    public function setId($id):User
    {
        $this->id = $id;

        return $this;
    }

    public function extractValues() : array
    {
        return [
            CommonArrayObjectKeyConstants::USER_KEY_NAME => [
                'id'=>$this->getId(),
                'name'=>$this->getName(),
                'job'=>$this->getJob(),
                'password'=>$this->getPassword(),
                'email'=>$this->getEmail(),
                'timeDeleted'=>$this->getTimeDeleted()
            ]
        ];
    }
	
	/**
	 * @return string
	 */
	public function getName():?String
	{
		return $this->name;
	}
	
	/**
	 * @param string $name
	 *
	 * @return User
	 */
	public function setName(string $name):User
	{
		$this->name = $name;
		
		return $this;
	}
	
	/**
	 * @return string
	 */
	public function getJob():?String
	{
		return $this->job;
	}
	
	/**
	 * @param string $job
	 *
	 * @return User
	 */
	public function setJob(string $job):User
	{
		$this->job = $job;
		
		return $this;
	}

    /**
     * @return Collection|NULL
     */
    public function getRoles():?Collection
    {
        return $this->roles;
    }

    /**
     * @return Collection|NULL
     */
    public function getPermissions():?Collection
    {
        return $this->permissions;
    }


    /**
     * @param string $address
     * @return User
     */
    public function setAddress(string $address): User
    {
        $this->address = $address;
        return $this;
    }

    /**
     * @return string
     */
    public function getAddress(): ?string
    {
        return $this->address;
    }

    /**
     * @param Role $role
     * @param bool $preventLoop
     * @return User
     */
    public function addRole(Role $role, bool $preventLoop = false): User
    {
        if ($preventLoop === false) {
            $role->addUser($this, true);
        }

        $this->roles[] = $role;
        return $this;
    }

    /**
     * @param Role $role
     * @param bool $preventLoop
     * @return User
     */
    public function removeRole(Role $role, bool $preventLoop = false): User
    {
        if ($preventLoop === false) {
            $role->removeUser($this, true);
        }
        $this->roles->removeElement($role);
        return $this;
    }


    /**
     * @param Permission $permission
     * @param bool $preventLoop
     * @return User
     */
    public function addPermission(Permission $permission, bool $preventLoop = false): User
    {
        if ($preventLoop === false) {
            $permission->addUser($this, true);
        }

        $this->permissions[] = $permission;
        return $this;
    }

    /**
     * @param Permission $permission
     * @param bool $preventLoop
     * @return User
     */
    public function removePermission(Permission $permission, bool $preventLoop = false): User
    {
        if ($preventLoop === false) {
            $permission->removeUser($this, true);
        }
        $this->permissions->removeElement($permission);
        return $this;
    }
}
```

Here is an example Role Entity and Permission Entity. Your Role Entity must implement the "RoleContract" and the Permission Entity must implement the "PermissionContract".

```
<?php

namespace App\API\V1\Entities;

use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping AS ORM;
use TempestTools\Moat\Contracts\RoleContract;
use Doctrine\Common\Collections\ArrayCollection;
use TempestTools\Moat\Entity\HasPermissionsOptimizedTrait;
use TempestTools\Scribe\Laravel\Doctrine\EntityAbstract;

/**
 * @ORM\Entity(repositoryClass="App\API\V1\Repositories\RoleRepository")
 * @ORM\Table(name="roles")
 * @ORM\HasLifecycleCallbacks
 */
class Role extends EntityAbstract implements RoleContract
{
    use HasPermissionsOptimizedTrait;
    /**
     * @ORM\Id
     * @ORM\Column(type="integer")
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    protected $id;

    /**
     * @ORM\Column(type="string", nullable=true)
     */
    protected $name;

    /**
     * @ORM\ManyToMany(targetEntity="App\API\V1\Entities\User", inversedBy="roles", cascade={"persist"}, fetch="EXTRA_LAZY")
     * @ORM\JoinTable(
     *     name="UserToRole",
     *     joinColumns={@ORM\JoinColumn(name="role_id", referencedColumnName="id", nullable=false, onDelete="CASCADE")},
     *     inverseJoinColumns={@ORM\JoinColumn(name="user_id", referencedColumnName="id", nullable=false, onDelete="CASCADE")}
     * )
     */
    private $users;

    /**
     * @ORM\ManyToMany(targetEntity="App\API\V1\Entities\Permission", mappedBy="roles", cascade={"persist"}, fetch="EXTRA_LAZY")
     */
    private $permissions;

    /**
     * User constructor.
     */
    public function __construct()
    {
        $this->users = new ArrayCollection();
        $this->permissions = new ArrayCollection();
        parent::__construct();
    }

    /**
     * @return int
     */
    public function getId():?int
    {
        return $this->id;
    }

    /**
     * @return string
     */
    public function getName():string
    {
        return $this->name;
    }

    /**
     * @return Collection|NULL
     */
    public function getPermissions(): ?Collection
    {
        return $this->permissions;
    }

    /**
     * @param string $name
     * @return Role
     */
    public function setName(string $name):Role
    {
        $this->name = $name;
        return $this;
    }

    /**
     * @return Collection|NULL
     */
    public function getUsers(): ?Collection
    {
        return $this->users;
    }


    /**
     * @param User $user
     * @param bool $preventLoop
     * @return Role
     */
    public function addUser(User $user, bool $preventLoop = false): Role
    {
        if ($preventLoop === false) {
            $user->addRole($this, true);
        }

        $this->users[] = $user;
        return $this;
    }

    /**
     * @param User $user
     * @param bool $preventLoop
     * @return Role
     */
    public function removeUser(User $user, bool $preventLoop = false): Role
    {
        if ($preventLoop === false) {
            $user->removeRole($this, true);
        }
        $this->users->removeElement($user);
        return $this;
    }

    /**
     * @param Permission $permission
     * @param bool $preventLoop
     * @return Role
     */
    public function addPermission(Permission $permission, bool $preventLoop = false): Role
    {
        if ($preventLoop === false) {
            $permission->addRole($this, true);
        }

        $this->permissions[] = $permission;
        return $this;
    }

    /**
     * @param Permission $permission
     * @param bool $preventLoop
     * @return Role
     * @internal param User $user
     */
    public function removePermission(Permission $permission, bool $preventLoop = false): Role
    {
        if ($preventLoop === false) {
            $permission->removeRole($this, true);
        }
        $this->permissions->removeElement($permission);
        return $this;
    }
}
```

```
<?php

namespace App\API\V1\Entities;

use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping as ORM;
use TempestTools\Moat\Contracts\PermissionContract;
use TempestTools\Scribe\Laravel\Doctrine\EntityAbstract;

/**
 * @ORM\Entity(repositoryClass="App\API\V1\Repositories\PermissionRepository")
 * @ORM\HasLifecycleCallbacks
 */
class Permission extends EntityAbstract implements PermissionContract
{
    /**
     * @ORM\Id
     * @ORM\Column(type="integer")
     * @ORM\GeneratedValue(strategy="AUTO")
     */
    protected $id;

    /**
     * @ORM\Column(type="string", nullable=true)
     */
    protected $name;

    /**
     * @ORM\ManyToMany(targetEntity="App\API\V1\Entities\User", inversedBy="permissions", cascade={"persist"}, fetch="EXTRA_LAZY")
     * @ORM\JoinTable(
     *     name="UserToPermission",
     *     joinColumns={@ORM\JoinColumn(name="permission_id", referencedColumnName="id", nullable=false, onDelete="CASCADE")},
     *     inverseJoinColumns={@ORM\JoinColumn(name="user_id", referencedColumnName="id", nullable=false, onDelete="CASCADE")}
     * )
     */
    private $users;

    /**
     * @ORM\ManyToMany(targetEntity="App\API\V1\Entities\Role", inversedBy="permissions", cascade={"persist"}, fetch="EXTRA_LAZY")
     * @ORM\JoinTable(
     *     name="RoleToPermission",
     *     joinColumns={@ORM\JoinColumn(name="permission_id", referencedColumnName="id", nullable=false, onDelete="CASCADE")},
     *     inverseJoinColumns={@ORM\JoinColumn(name="role_id", referencedColumnName="id", nullable=false, onDelete="CASCADE")}
     * )
     */
    private $roles;

    /**
     * User constructor.
     */
    public function __construct()
    {
        $this->users = new ArrayCollection();
        $this->roles = new ArrayCollection();
        parent::__construct();
    }

    /**
     * @return int
     */
    public function getId():?int
    {
        return $this->id;
    }

    /**
     * @return string
     */
    public function getName(): string
    {
        return $this->name;
    }

    /**
     * @param string $name
     * @return Permission
     */
    public function setName(string $name): Permission
    {
        $this->name = $name;
        return $this;
    }


    /**
     * @return Collection|NULL
     */
    public function getUsers(): ?Collection
    {
        return $this->users;
    }


    /**
     * @return Collection|NULL
     */
    public function getRoles(): ?Collection
    {
        return $this->roles;
    }

    /**
     * @param User $user
     * @param bool $preventLoop
     * @return Permission
     */
    public function addUser(User $user, bool $preventLoop = false): Permission
    {
        if ($preventLoop === false) {
            $user->addPermission($this, true);
        }

        $this->users[] = $user;
        return $this;
    }

    /**
     * @param User $user
     * @param bool $preventLoop
     * @return Permission
     */
    public function removeUser(User $user, bool $preventLoop = false): Permission
    {
        if ($preventLoop === false) {
            $user->removePermission($this, true);
        }
        $this->users->removeElement($user);
        return $this;
    }

    /**
     * @param Role $role
     * @param bool $preventLoop
     * @return Permission
     */
    public function addRole(Role $role, bool $preventLoop = false): Permission
    {
        if ($preventLoop === false) {
            $role->addPermission($this, true);
        }

        $this->roles[] = $role;
        return $this;
    }

    /**
     * @param Role $role
     * @param bool $preventLoop
     * @return Permission
     */
    public function removeRole(Role $role, bool $preventLoop = false): Permission
    {
        if ($preventLoop === false) {
            $role->removePermission($this, true);
        }
        $this->roles->removeElement($role);
        return $this;
    }
}

```

## Your controller must implement the following

The Middleware can only be used with controllers the implement the following Contracts "HasArrayHelperContract" and "HasUserContract".

The Skeleton includes controller examples that implement these things already.

## Storing permissions in your database

Permissions and Roles can be stored in the DB and assigned to the user in order to add those permissions for those types of actions to the user.

Here is an example of the skeletons migrations:

```
$authenticatePerm = new Permission();
        $authenticatePerm->setName('auth/authenticate:POST');
        $refreshPerm = new Permission();
        $refreshPerm->setName('auth/refresh:GET');
        $mePerm = new Permission();
        $mePerm->setName('auth/me:GET');

        $userRole = new Role();
        $userRole->setName('user');
        $userRole->addPermission($refreshPerm);
        $userRole->addPermission($mePerm);
        //$userRole->setPermissions(new ArrayCollection([$refreshPerm, $mePerm]));
        $adminRole = new Role();
        $adminRole->setName('admin');
        $superAdminRole = new Role();
        $superAdminRole->setName('super-admin');

        /** @var User $baseUser */
        $baseUser = $this->em->getRepository(User::class)->find(1);
        $baseUser->addRole($userRole);
        $baseUser->addRole($adminRole);
        $baseUser->addRole($superAdminRole);

        $this->em->persist($authenticatePerm);
        $this->em->persist($refreshPerm);
        $this->em->persist($mePerm);

        $this->em->persist($userRole);
        $this->em->persist($adminRole);
        $this->em->persist($superAdminRole);

        $this->em->persist($baseUser);

        $this->em->flush();
```

The Skeleton applications Role Repository also has convenience methods in place for adding these.

Here is an example using the convenience methods.

```
$em = $this->em();
$repo = $em->getRepository(Role::class);
$repo->buildPermissions([
	'user'=>[
		'/contexts/user/users/{user}/albums',
	],
	'admin'=>[
		'/contexts/admin/users/{user}/albums',
	],
]);
```
 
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

softwareUsage.csv
software, alex, carol, juliana, shu
git,x,2.0,,x
svn,x,2.0,,x
php,,,5.0,x
python,,3.3,,3.3
jquery,1.2,2.0,,x


users.csv
alex,alex zhang,zhangalex@fake.com
carol,carol peng,pengcarol@fake.com
juliana,juliana peng,pengjuli@fake.com
shu,shu zhang,zhangshu@fake.com


test.py
import csv

def convertUser(user):
   ret = {}
   ret['id'] = user[0]
   ret['name'] = user[1]
   ret['email'] = user[2]
   return ret

def getAllUsers(): 
   with open('users.csv', 'r') as csvfile:
      reader = csv.reader(csvfile, delimiter=',')
      users={}
      for row in reader:
         users[row[0].strip()] = {'id':row[0].strip(),'name':row[1].strip(),'email':row[2].strip()}
      return users
	  
def getAllSoftwares(allusers):
   with open('softwaresUsage.csv', 'r') as csvfile:
      reader = csv.reader(csvfile, delimiter=',')
      userids = next(reader)[1:]
      users=[]
      for userid in userids:
         userid = userid.strip()
         if(userid in allusers):
            users.append(allusers[userid])
         else:
            users.append({'id':userid,'name':'','email':''})
         
      softwares=[]
      for row in reader:
         name = row[0]
         usage={}
         idx = 0
         for userid in userids:
            idx+=1
            if not row[idx]:
               continue	
            usage[userid] = row[idx].strip()			   
         software = {}
         software['name'] = name
         software['usage'] = usage
         softwares.append(software)
      return {'users':users, 'softwares':softwares}

print(getAllSoftwares(getAllUsers()))
   
 app.js
angular.module('softwareRequestApp', [])
	.controller("MainCtrl", ["$scope", "userService", "softwareService", 
	function($scope, userService, softwareService){
		$scope.currentPage = 0;
		$scope.pageSize = 3;
		
		$scope.allUsers = softwareService.getAllUsers();
		$scope.currentUser = userService.getCurrentUser();
		$scope.softwares = softwareService.query();
		$scope.numberOfPages=
			Math.ceil(($scope.softwares.length - 1)/($scope.pageSize -1));                
		
		$scope.addSoftware = function() {
			softwareService.addSoftware($scope.newSoftware);
		};	
		
		$scope.submit = function() {
			softwareService.submit();
		};
	}])
	.filter('startFrom', function() {
		return function(input, start) {
			start = +start; //parse to int
			return input.slice(start);
		}
	})
	.factory("userService", ["$http", function($http){
		var users = [
			{	id:"alex", name:"alex zhang", isadmin:false, email:"zhangalex@fake.com"},
			{	id:"carol", name:"carol peng", isadmin:false, email:"pengcarol@fake.com"},
			{	id:"juliana", name:"juliana peng", isadmin:true, email:"pengjuli@fake.com"},
			{	id:"shu", name:"shu zhang", isadmin:false, email:"zhangshu@fake.com"},
		];
		var currentUser = null;
		return {
			getCurrentUser : function() {
				return currentUser;
			},
			getAllUsers : function() {
				return users;
			},
			login : function(name, password) {
				var result = $.grep(users, function(item){ return item.id === name; });
				if(result.length == 1)
					currentUser = result[0];
				else
					throw "login software error";
			},
			logout : function() {
				currentUser = null;
			},
			isLogin : function()
			{
				return (currentUser == null);
			}
		};
	}])
	.factory("softwareService", ["$http", "userService", function($http, userService){
		var softwares = [
			{name: "git", usage: [true, "2.0", false, true ]},
			{name: "svn", usage: [true, "2.0", false, true ]},
			{name: "php", usage: [false, false, "5.0", true ]},
			{name: "python", usage: [false, "3.3", false, "3.3" ]},
			{name: "jquery", usage: ["1.2", "2.0", false, true ]}
		];
		
		return {
			
			query : function() {
				return softwares;
			},
			
			submit : function()
			{
				var data = {users: userService.getAllUsers(), softwares: softwares};
				alert(JSON.stringify(data) );
			},
			
			getAllUsers : function() {
				return userService.getAllUsers();
			},
			
			addSoftware : function(software) {
				var result = $.grep(softwares, function(item){ return item.name === software.name});
				if(result.length == 0) {
					var usage = [true, false, false, false];
					if(software.notes)
						usage[0] = software.notes;
					s = {};
					s.name = software.name;
					s.usage = usage;
					softwares.push(s);
				}
				else
					throw "add software error";
			}
		};
	}])
	.directive( 'editInPlace', function() {
		return {
			restrict: 'E',
			scope: { value: '=' },
			template: '<span ng-click="edit()" ng-bind="value"></span><input ng-model="value"></input>',
			link: function ( $scope, element, attrs ) {
      			var inputElement = angular.element( element.children()[1] );
				element.addClass( 'edit-in-place' );
				$scope.editing = false;
				  
				  // ng-click handler to activate edit-in-place
				$scope.edit = function () {
					$scope.editing = true;
					
					// We control display through a class on the directive itself. See the CSS.
					element.addClass( 'active' );
					
					// And we must focus the element. 
					// `angular.element()` provides a chainable array, like jQuery so to access a native DOM function, 
					// we have to reference the first element in the array.
					inputElement[0].focus();
				};
				  
				// When we leave the input, we're done editing.
				inputElement.prop( 'onblur', function() {
					$scope.editing = false;
					element.removeClass( 'active' );
				});
			}
		};
	});

index.html

<html ng-app="softwareRequestApp">
<head>
	<style>
		.edit-in-place span {
		  cursor: pointer;
		}

		.edit-in-place input {
		  display: none;
		}

		.edit-in-place.active span {
		  display: none;
		}

		.edit-in-place.active input {
		  display: inline-block;
		}
	</style>
	<title>Request Software</title>
	<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>
	<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.11/angular.js"></script>
	<script src="app.js"></script>
</head>
<body ng-controller="MainCtrl">
	<div class="nav">
	</div>
	<div class="add-software">
		<form ng-submit="addSoftware()">
			<input type="text" ng-model="newSoftware.name">
			<input type="text" ng-model="newSoftware.notes">
			<input type="submit" value="Add">
		</form>
	</div>
	<div class="main">
		<button ng-disabled="currentPage == 0" ng-click="currentPage=currentPage-1">
			Previous
		</button>
		{{currentPage+1}}/{{numberOfPages}}
		<button ng-disabled="currentPage >= numberOfPages" ng-click="currentPage=currentPage+1">
			Next
		</button>
		<table>
			<thead>
			<tr>
				<td>Software</td>
				<td tabindex="{{$index}}">{{allUsers[0].name}}</td>
				<td ng-repeat="u in allUsers | startFrom: currentPage*(pageSize-1) + 1 | limitTo:pageSize -1 ">
					{{u.name}}
				</td>
			</tr>
			</thead>
			<tr ng-repeat="s in softwares">
			    <td>{{s.name}}</td>
				<td><edit-in-place value="s.usage[0]"></edit-in-place></td>
				<td ng-repeat="use in s.usage | startFrom: currentPage*(pageSize-1) + 1 | limitTo:pageSize -1 
				track by $index">
					{{use}}
				</td>
			</tr>
		</table>
	</div>
	<div class="submit">
		<button ng-click="submit()">Save Changes</button>
	</div>
</body>
</html>

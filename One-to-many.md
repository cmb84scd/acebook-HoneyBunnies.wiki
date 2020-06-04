```
class Manager < ActiveRecord::Base
  has_many :employees
end
class Employee < ActiveRecord::Base
  belongs_to :manager     # foreign key - manager_id
end
```

(https://api.rubyonrails.org/classes/ActiveRecord/Associations/ClassMethods.html)
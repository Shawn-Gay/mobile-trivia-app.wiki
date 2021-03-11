A List is similar to an Array in JavaScript.

void main(){
List people = ['shawn','luke','terry'];
people.add('garry'); // [...people, 'garry']
people.remove('shawn'); // same List as above, without 'shawn'
print(people);
}

Bad practice:
List adjectives = ['loud', 'soft', 'big'];
adjectives.add(30);  // [...adjectives, 30]

Good practice:
List<String> adjectives = ['loud', 'soft', 'big'];
// cannot add an integer.

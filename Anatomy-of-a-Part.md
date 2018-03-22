A part file is an xml file that CBLoader uses for adding content to the Character Builder.

It has a root node called `<d20Rules>`, with an optional attribute game-system (Which does not appear to have any use)

Within this, there are a few different kinds of nodes that can be used. The most common is `<RulesElement>`, which indicates a full RulesElement, to be transposed directly into the combined file (Overwriting any existing data there). There also exist two other modifier nodes: `<AppendNodes>` and `<RemoveNodes>`.

# `<RulesElement>`
When CBLoader encounters a <RulesElement> within a .part, it will search the combined file for an element with the same internal-id. If it exists, CBLoader will replace the original Element with the one from the .part. If there is no such element, CBLoader will attach it on at the end.

Advantages:

* You know exactly what the final RulesElement will look like.

Disadvantages:

* Can cause conflicts between .parts

When to use:

* When adding new content, or completely rewriting existing content.

# `<AppendNodes>`
When CBLoader encounters an `<AppendNodes>` within a .part, it will search the combined file for a matching part. If there is no such part, it will ignore the node. If it does find a matching ID, it will append the contents to the existing RulesElement.

Advantages:

* Does not override existing content, and therefore is less likely to create .part conflicts.
* Great for adding Categories to powers or Skill Trainings

Disadvantages:
* Does not work if there is not power to append to.
* Will always apply new contents to the end of an element. [Correct as of 1.1.4]

When to use:
* Whenever adding categories to existing elements, new weapons to proficiency groups, etc.

# `<RemoveNodes>`
When CBLoader encounters a <RemoveNodes> within a .part, it will search the combined file for a matching part. If there is no such part, it will ignore the node. If it does find a matching ID, it will remove ANY sub element from the RulesElement. THIS INCLUDES THE `<rules>` ELEMENT. If you wish to remove something within a <rules> element, simply refer to it as you would any element within the main RulesElement.

Advantages:
* Allows you to remove a single element from within a RulesElement.

Disadvantages:

* Very dangerous if improperly applied.

When to use:

* When there is a single line that needs removing.
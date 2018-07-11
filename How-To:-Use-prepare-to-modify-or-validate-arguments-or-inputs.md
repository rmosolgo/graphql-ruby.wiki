Added in [#646](https://github.com/rmosolgo/graphql-ruby/pull/646) you can use the `prepare` feature to validate/modify arguments/inputs provided by the client/user.

See also: [GraphQL » Guides » Fields » Arguments](http://graphql-ruby.org/fields/arguments.html)

### New Class-Based API

    class ThingMutation < GraphQL::Schema::Mutation
      argument :id, ID, required: true
      argument :name, String, required: false, prepare: :sanitize

      field :thing, ThingType, null: false

      def resolve(id:, name:)
        thing = Thing.find(id)
        thing.name = name
        thing.save!

        {
          thing: thing
        }
      end

      def sanitize(val)
        "#{val} ...sanitized!"
      end
    end

### Old Define-Style API

    ThingMutation = GraphQL::Relay::Mutation.define do
      input_field :id, !types.ID
      input_field :name, types.String, prepare: -> (val, ctx) do
        "#{val} ...sanitized!"
      end

      return_field :thing, ThingType

      resolve -> (object, inputs, ctx) do
        thing = Thing.find(id)
        thing.name = name
        thing.save!

        {
          thing: thing
        }
      end
    end

### Old Define-Style API with shared code

Via [#1182](https://github.com/rmosolgo/graphql-ruby/issues/1182)

    module SanitizedInputField
      def self.call(target, *args, **kwargs, &block)
        argument = GraphQL::Define::AssignArgument.call(target, *args, **kwargs, &block)

        argument.prepare = -> (val, ctx) do
          "#{val} ...sanitized!"
        end
      end
    end

    GraphQL::Relay::Mutation.accepts_definitions(
      sanitized_input_field: SanitizedInputField
    )

    ThingMutation = GraphQL::Relay::Mutation.define do
      sanitized_input_field :name, types.String
    end
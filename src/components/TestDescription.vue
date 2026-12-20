<template>
  <form
    style="max-width: 650px"
    @submit.prevent
  >
    <div class="test-description-row">
      <div class="test-description-categories">
        <label
          for="test-description-categories"
          class="test-description-label"
        >
          Category
        </label>
        <select
          id="test-description-categories"
          class="test-description-select"
          :value="category"
          @change="$emit('update:category', $event.target.value)"
        >
          <option
            v-for="categoryOption in categories"
            :value="categoryOption"
            :key="'categories-' + categoryOption"
          >
            {{ categoryOption }}
          </option>
        </select>
      </div>

      <div class="test-description-title">
        <label
          for="test-description-title"
          class="test-description-label"
        >
          Test Title
        </label>
        <CodeMirror
          v-model="innerTitle"
          id="test-description-title"
          class="test-description-input-container"
          language="md"
          style="--default-height: 25px;max-width: 650px;"
        />
      </div>
    </div>

    <label
      for="test-description"
      class="test-description-label"
    >
      Test Description
    </label>
    <CodeMirror
      id="test-description"
      :modelValue="description"
      class="test-description-input-container"
      language="md"
      style="--default-height: calc(25px * 3)"
      @update:model-value="$emit('update:description', $event)"
    />
    <div class="test-description-lint-errors">
      <div v-if="descriptionRequiresTrim">
        <strong>LINTER:</strong>
        Line starts or ends with whitespace.
      </div>
      <div v-if="descriptionOverflows">
        <strong>LINTER:</strong>
        Line is longer than 80 characters.
      </div>
      <div v-if="descriptionMissingClosingGrave">
        <strong>LINTER:</strong>
        Missing closing grave (`).
      </div>
    </div>
  </form>
</template>

<script>
import { categories } from '@/helpers/categories.js';
import { asyncify } from '@/helpers/helpers.js';

export default {
  name: 'TestDescription',
  components: {
    CodeMirror: asyncify(() => import('@/components/CodeMirror.vue'))
  },
  props: {
    category: {
      type: String,
      default: ''
    },
    description: {
      type: String,
      default: ''
    },
    title: {
      type: String,
      default: ''
    }
  },
  emits: [
    'update:category',
    'update:description',
    'update:title'
  ],
  constants: {
    categories
  },
  data: function () {
    return {
      innerTitle: ''
    };
  },
  computed: {
    testTitle: function () {
      let title = this.innerTitle || '';
      title = title.trim();

      const firstWord = title.split(' ')[0];
      const markdownHeadings = [
        '#',
        '##',
        '###',
        '####',
        '#####',
        '######'
      ];
      /**
       * Detect if any words START with ANY amount of pound signs followed
       * directly by a letter (not a space). Then split on them. If the first
       * item in the array is an empty string, then the first word had a
       * pound sign(s) touching it.
       *
       * Finds:
       * '#My example'
       * '#####Another example'
       * '##test'
       *
       * Does not find:
       * 'Ensures `#` in ID is...'
       * 'Some#Text'
       * 'My ###Words'
       *
       * @type {string}
       */
      const firstWordIsJoinedHeading = firstWord.split(/#+\w/)[0] === '';

      if (markdownHeadings.includes(firstWord)) {
        // Remove heading
        title = title
          .split(' ')
          .slice(1)
          .join(' ');
      } else if (firstWordIsJoinedHeading) {
        let titleWords = title.split(' ');
        while (titleWords[0].startsWith('#')) {
          titleWords[0] = titleWords[0].replace('#', '');
        }
        title = titleWords.join(' ');
      }

      return '# ' + title;
    },
    descriptionMissingClosingGrave: function () {
      return ([...this.description.matchAll('`')].length % 2) !== 0;
    },
    descriptionLines: function () {
      return this.description
        .replaceAll('\r\n', '\n')
        .replaceAll('\r', '\n')
        .split('\n');
    },
    descriptionRequiresTrim: function () {
      const length = this.descriptionLines.length;
      const lastLine = this.descriptionLines[length - 1];
      const secondToLastLine = this.descriptionLines[length - 2];
      if (lastLine.startsWith('* ') && secondToLastLine.trim() === '') {
        return this.descriptionLines
          .slice(0, -3)
          .filter((line) => {
            return line.length !== line.trim().length;
          })
          .length;
      }
      return this.descriptionLines
        .slice(0, -1)
        .filter((line) => {
          return line.length !== line.trim().length;
        })
        .length;
    },
    descriptionOverflows: function () {
      return this.descriptionLines
        .filter((line) => {
          return (
            line.length > 80 &&
            !line.startsWith('* http')
          );
        })
        .length;
    }
  },
  watch: {
    title: function (value) {
      this.innerTitle = value;
    },
    testTitle: function (value) {
      this.$emit('update:title', value);
    }
  },
  created: function () {
    if (this.title?.startsWith('# ')) {
      this.innerTitle = this.title.replace('# ', '');
    } else if (this.title) {
      this.innerTitle = this.title;
    }
  }
};
</script>

<style>
.test-description-row {
  display: flex;
  align-items: start;
  gap: 1rem;
  flex-wrap: wrap;
}
.test-description-categories {
  flex-grow: 1;
}
.test-description-title {
  flex-grow: 100000;
}
.test-description-label {
  margin-top: 10px;
  font-weight: bold;
}
.test-description-select {
  width: 100%;
  background: var(--code-mirror-gutter);
  border: 10px solid var(--toolbar-background);
  border-radius: 0px 20px 20px 20px;
  padding: 3px 10px;
  color: currentcolor;
}
.test-description-input-container {
  background: var(--toolbar-background);
  border-radius: 0px 40px 40px;
  padding: 15px;
}
.test-description-lint-errors {
  color: var(--hljs-tag);
  padding: 8px 0px 0px 17px;
}
</style>

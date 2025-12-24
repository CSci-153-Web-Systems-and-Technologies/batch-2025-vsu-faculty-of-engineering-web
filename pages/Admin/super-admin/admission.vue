<template>
  <div class="p-6 mx-auto space-y-6 max-w-7xl">
    <!-- Header -->
    <div class="flex flex-col">
      <span class="text-4xl font-bold text-red-900 font-montserrat">
        Manage Admission Sections
      </span>
      <span class="text-xs text-gray-600 font-montserrat">
        Manage the content displayed on the Admission page
      </span>
    </div>

    <!-- 2-column layout -->
    <div class="grid gap-6 lg:grid-cols-12">
      <!-- LEFT: Section selector -->
      <aside class="lg:col-span-4 xl:col-span-3">
        <div class="p-4 bg-white border border-gray-200 shadow-sm lg:sticky lg:top-6 rounded-2xl">
          <div class="flex items-start justify-between gap-3">
            <div class="space-y-1">
              <p class="text-sm font-semibold text-gray-900">Sections</p>
              <p class="text-xs text-gray-500">
                Pick a section to edit its cover, video, and content.
              </p>
            </div>

            <span
              v-if="selectedLabel"
              class="rounded-full bg-gray-100 px-2 py-1 text-[11px] font-medium text-gray-700 text-center"
            >
              {{ selectedLabel }}
            </span>
          </div>

          <!-- Dropdown -->
          <div class="mt-4">
            <UiSelect v-model="selectedSection">
              <UiSelectTrigger placeholder="Select a section" />
              <UiSelectContent>
                <UiSelectLabel>Admission Sections</UiSelectLabel>
                <UiSelectSeparator />

                <!-- Default sections -->
                <UiSelectGroup>
                  <UiSelectLabel>Default</UiSelectLabel>
                  <UiSelectItem
                    v-for="section in staticSections"
                    :key="section.id"
                    :value="section.id"
                    :text="section.label"
                  />
                </UiSelectGroup>

                <!-- Extra sections -->
                <template v-if="extraOptions.length">
                  <UiSelectSeparator />
                  <UiSelectGroup>
                    <UiSelectLabel>Extras</UiSelectLabel>
                    <UiSelectItem
                      v-for="s in extraOptions"
                      :key="s.id"
                      :value="s.id"
                      :text="s.label"
                    />
                  </UiSelectGroup>
                </template>
              </UiSelectContent>
            </UiSelect>
          </div>

          <!-- Quick pick list -->
          <div class="mt-4 space-y-3">
            <div class="text-xs font-semibold tracking-wide text-gray-500 uppercase">
              Quick pick
            </div>

            <div class="space-y-1">
              <UiButton
                v-for="opt in allOptions"
                :key="opt.id"
                type="button"
                size="sm"
                variant="ghost"
                class="flex items-center justify-between w-full gap-3 px-3 py-2 text-sm border rounded-medium"
                :class="
                  selectedSection === opt.id
                    ? 'bg-red-900 text-white border-red-900 shadow-sm hover:bg-red-900/90'
                    : 'bg-white text-gray-800 border-gray-200 hover:bg-gray-50'
                "
                @click="selectedSection = opt.id"
              >
                <!-- Label -->
                <span
                  class="truncate"
                  :class="selectedSection === opt.id ? 'font-semibold' : 'font-normal'"
                >
                  {{ opt.label }}
                </span>

                <!-- Extra badge -->
                <span
                  v-if="isExtraId(opt.id)"
                  class="shrink-0 rounded-full px-2 py-0.5 text-[11px] font-semibold border"
                  :class="
                    selectedSection === opt.id
                      ? 'bg-red-900 text-white border-red-900'
                      : 'bg-white text-gray-600 border-gray-300'
                  "
                >
                  Extra
                </span>
              </UiButton>
            </div>

            <div class="p-3 text-xs text-gray-600 border border-gray-200 rounded-xl bg-gray-50">
              <span class="font-semibold">Tip:</span>
              The Undergraduate and extra sections can be hidden/shown on public via the
              toggle on the right.
            </div>
          </div>
        </div>
      </aside>

      <!-- RIGHT: Editor / form -->
      <section class="lg:col-span-8 xl:col-span-9">
        <div class="p-4 bg-white border border-gray-200 shadow-sm rounded-2xl">
          <div class="flex items-start justify-between gap-3">
            <div class="space-y-1">
              <p class="text-sm font-semibold text-gray-900">Editor</p>
              <p class="text-xs text-gray-500">
                Cover image, promotional video, and content for the selected section.
              </p>
            </div>

            <div
              v-if="selectedLabel"
              class="px-3 py-1 text-xs font-semibold text-red-900 rounded-full bg-red-50"
            >
              Editing: {{ selectedLabel }}
            </div>
          </div>

          <div class="mt-4">
            <!-- Empty state -->
            <div
              v-if="!selectedSection"
              class="flex min-h-[240px] items-center justify-center rounded-2xl border border-dashed border-gray-300 bg-gray-50 p-8 text-center"
            >
              <div class="space-y-2">
                <p class="text-sm font-semibold text-gray-800">
                  Select a section on the left
                </p>
                <p class="text-xs text-gray-500">
                  Choose a section to load its saved content.
                </p>
              </div>
            </div>

            <!-- Loaded state -->
            <div v-else class="space-y-6">
              <!-- Visibility toggle: Undergraduate + extras -->
              <div v-if="isUndergrad || isExtraSection" class="p-4 border rounded-xl">
                <div class="flex items-start justify-between gap-6">
                  <div>
                    <h3 class="font-semibold text-gray-900">
                      {{ isUndergrad ? 'Show Undergraduate on public' : 'Show on public' }}
                    </h3>
                    <p class="text-sm text-gray-600">
                      When unchecked, this section is hidden from the public navbar and
                      direct links will return 404 / not be displayed.
                    </p>
                  </div>

                  <label class="flex items-center gap-3 cursor-pointer select-none">
                    <!-- Text -->
                    <span
                      class="text-sm font-medium"
                      :class="showSectionPublic ? 'text-emerald-700' : 'text-red-600'"
                    >
                      {{ showSectionPublic ? 'Visible' : 'Hidden' }}
                    </span>

                    <!-- Toggle track + thumb -->
                    <span
                      class="relative inline-flex items-center h-6 transition-colors duration-200 rounded-full w-11"
                      :class="showSectionPublic ? 'bg-emerald-500' : 'bg-red-900'"
                    >
                      <span
                        class="inline-block w-5 h-5 transition-transform duration-200 transform bg-white rounded-full shadow"
                        :class="showSectionPublic ? 'translate-x-5' : 'translate-x-0'"
                      ></span>
                    </span>

                    <!-- Actual checkbox (hidden) -->
                    <input
                      type="checkbox"
                      class="sr-only"
                      v-model="showSectionPublic"
                      @change="saveVisibility"
                    />
                  </label>
                </div>

                <p v-if="visSavedAt" class="mt-2 text-xs text-gray-500">
                  Updated: {{ visSavedAt }}
                </p>
              </div>

              <!-- Title / Name - only for extra sections -->
              <div
                v-if="isExtraSection"
                class="p-4 border border-gray-200 rounded-xl bg-gray-50"
              >
                <div class="mb-3">
                  <p class="text-sm font-semibold text-gray-900">Extra Section Title</p>
                  <p class="text-xs text-gray-600">
                    Leave empty to display as
                    <span class="font-semibold">"Extra Section"</span>.
                  </p>
                </div>

                <form class="space-y-3" @submit.prevent="onSubmitTitle">
                  <Field v-slot="{ componentField, errorMessage }" name="sectionTitle">
                    <div class="space-y-1">
                      <label class="text-sm font-semibold text-gray-900">
                        Name / Title Section
                      </label>
                      <p class="text-xs text-gray-600">
                        This appears in the public navbar if the section is visible.
                      </p>

                      <UiInput
                        v-bind="componentField"
                        placeholder="Enter section title (optional)"
                      />

                      <p v-if="errorMessage" class="mt-1 text-xs text-red-600">
                        {{ errorMessage }}
                      </p>
                    </div>
                  </Field>

                  <div class="flex items-center gap-2">
                    <UiButton type="submit" class="text-white bg-red-900 hover:bg-red-800" :disabled="saving">
                      Save Title
                    </UiButton>
                  </div>
                </form>
              </div>

              <!-- Shared cover + video + content block -->
              <AdminSectionMediaContent
                :coverImageUrl="form.coverImageUrl"
                :pendingCoverPreview="pendingCoverPreview"
                v-model:content="form.content"
                v-model:videoUrl="form.videoUrl"
                :isEditing="isEditing"
                :isDirty="isDirty"
                :saving="saving"
                :showVideoField="true"
                :imageUploadHandler="handleEditorImageUpload"
                :notice="notice"
                @clear-notice="notice = null"
                @cover-change="handleImage"
                @toggle-edit="toggleEdit"
                @save="saveSection"
              />
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, watch } from 'vue'
import AdminSectionMediaContent from '@/components/Admin/AdminSectionMediaContent.vue'
import { useMultiSectionContent } from '@/composables/useMultiSectionContent'

// vee-validate
import { Field, useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/yup'
import { object, string } from 'yup'

definePageMeta({
  middleware: ['auth'],
  roles: ['super_admin'],
  layout: 'super-admin',
})

/**
 * Static admission sections
 */
const staticSections = [
  { id: 'why_choose_vsu', label: 'Why Choose VSU?' },
  { id: 'undergraduate', label: 'Undergraduate' },
  { id: 'graduate', label: 'Graduate' },
] as const

/**
 * Reuse composable in "admission" mode
 */
const {
  isEditing,
  selectedSection,
  saving,
  form,
  pendingCoverPreview,
  extraSections,
  showSectionPublic,
  visSavedAt,
  notice,
  isExtraSection,
  isUndergrad,
  isDirty,
  handleImage,
  handleEditorImageUpload,
  saveTitle,
  saveSection,
  toggleEdit,
  saveVisibility,
} = useMultiSectionContent('admission')

/**
 * Extra section options (id + label) for dropdown
 */
const extraOptions = computed(() =>
  (extraSections.value ?? []).map((s: any) => ({
    id: s.id,
    label: s.title && String(s.title).trim() ? String(s.title).trim() : 'Extra Section',
  })),
)

/**
 * Unified list for Quick pick buttons
 */
const allOptions = computed(() => [
  ...staticSections.map((s) => ({ id: s.id, label: s.label })),
  ...extraOptions.value,
])

/**
 * Label for the current selection (chip + header)
 */
const selectedLabel = computed(() => {
  const hit = allOptions.value.find((o) => o.id === selectedSection.value)
  return hit?.label ?? ''
})

/**
 * Helper: determine if an option id belongs to extras
 */
function isExtraId(id: string) {
  return extraOptions.value.some((x) => x.id === id)
}

/**
 * Title form (vee-validate) — same behavior as manage_about
 */
const { handleSubmit, resetForm } = useForm({
  validationSchema: toTypedSchema(
    object({
      sectionTitle: string()
        .transform((v) => (typeof v === 'string' ? v.trim() : v))
        .max(60, 'Title must be 60 characters or less')
        .nullable()
        .default(''),
    }),
  ),
  initialValues: { sectionTitle: '' },
})

/**
 * Keep title input in sync when switching sections or when form.title updates.
 */
watch(
  [selectedSection, () => form.value.title],
  () => {
    resetForm({
      values: { sectionTitle: (form.value.title ?? '').toString() },
    })
  },
  { immediate: true },
)

/**
 * Save title for extra sections
 */
const onSubmitTitle = handleSubmit(async (values) => {
  form.value.title = (values.sectionTitle ?? '').toString()
  await saveTitle()

  try {
    // if you use Sonner or similar toast
    useSonner('Saved!', {
      description: form.value.title.trim()
        ? `Section title updated to "${form.value.title.trim()}".`
        : 'Title cleared (will show as "Extra Section").',
    })
  } catch {
    // fallback: inline notice
    notice.value = { type: 'success', title: 'Title saved successfully.' }
  }
})

/**
 * Auto-select the first section (Why Choose VSU) so editor loads immediately.
 */
watch(
  allOptions,
  (opts) => {
    if (!selectedSection.value && opts.length > 0) {
      selectedSection.value = opts[0].id
    }
  },
  { immediate: true },
)
</script>

<style>
.bg-maroon {
  background-color: #740505;
}
.ProseMirror {
  outline: none !important;
}
.EditorContent {
  border: 1px solid #e5e7eb;
  border-radius: 0.375rem;
  padding: 1rem;
  min-height: 300px;
  background-color: #ffffff;
}
.resizable-image {
  max-width: 100%;
  height: auto;
  display: block;
  margin: 0.5rem 0;
}
.EditorContent span[style*='font-size'],
.EditorContent span[style*='color'] {
  display: inline-block;
}
</style>

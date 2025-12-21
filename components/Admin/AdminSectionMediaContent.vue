<!-- components/Admin/AdminSectionMediaContent.vue -->
<template>
  <div class="space-y-5">
    <!-- Notice banner -->
    <transition name="fade">
      <div v-if="notice" class="mb-2">
        <div
          class="flex items-start justify-between gap-3 rounded-xl border px-4 py-3 text-sm shadow-sm"
          :class="
            notice.type === 'success'
              ? 'border-emerald-200 bg-emerald-50 text-emerald-900'
              : 'border-red-200 bg-red-50 text-red-900'
          "
        >
          <div class="flex items-start gap-2">
            <span
              class="mt-0.5 inline-flex h-5 w-5 items-center justify-center rounded-full border border-current text-[11px] font-bold leading-none"
              aria-hidden="true"
            >
              {{ notice.type === 'success' ? '✓' : '!' }}
            </span>
            <span class="leading-relaxed">{{ notice.title }}</span>
          </div>

          <UiButton
            type="button"
            variant="ghost"
            class="h-8 w-8 rounded-full p-0 text-current hover:bg-black/5"
            @click="$emit('clear-notice')"
            aria-label="Close notice"
          >
            ×
          </UiButton>
        </div>
      </div>
    </transition>

    <!-- Main grid -->
    <div class="grid gap-6">
      <!-- Cover Image -->
      <section class="rounded-2xl border border-gray-200 bg-white p-4 shadow-sm">
        <div class="mb-3 flex items-start justify-between gap-3">
          <div>
            <h3 class="text-sm font-semibold text-gray-900">Cover Image</h3>
            <p class="mt-1 text-xs text-gray-500">
              Upload a cover image. It will appear at the top of the public page.
            </p>
          </div>

          <span
            v-if="pendingCoverPreview"
            class="rounded-full bg-amber-50 px-2 py-1 text-[11px] font-semibold text-amber-700 ring-1 ring-amber-200"
          >
            Not saved
          </span>
        </div>

        <UiSingleImageUpload
          :imageUrl="coverPreviewUrl"
          @change="(e) => $emit('cover-change', e)"
        />

        <p v-if="pendingCoverPreview" class="mt-2 text-xs text-amber-700">
          This image is not saved yet — it will be uploaded when you click
          <b>Save Changes</b>.
        </p>
      </section>

      <!-- Promotional Video (optional) -->
      <section
        v-if="showVideoField"
        class="rounded-2xl border border-gray-200 bg-white p-4 shadow-sm"
      >
        <div class="mb-3">
          <h3 class="text-sm font-semibold text-gray-900">
            {{ videoLabel }}
            <span class="text-xs font-normal text-gray-500">(optional)</span>
          </h3>
          <p class="mt-1 text-xs text-gray-500">
            {{ videoHint }}
          </p>
        </div>

        <!-- Use UiInput + UiButton (requested) -->
        <div class="flex flex-col gap-3 sm:flex-row sm:items-center">
          <UiInput
            v-model="videoModel"
            type="url"
            class="w-full"
            :placeholder="videoPlaceholder"
          />

          <UiButton
            type="button"
            variant="outline"
            class="shrink-0"
            :disabled="!videoModel.trim()"
            @click="clearVideo"
          >
            Clear
          </UiButton>
        </div>

        <!-- Video preview (if we can build an embed URL) -->
        <div
          v-if="normalizedVideoEmbedUrl"
          class="mt-4 overflow-hidden rounded-xl border bg-black"
        >
          <div class="aspect-video w-full">
            <iframe
              :src="normalizedVideoEmbedUrl"
              class="h-full w-full"
              frameborder="0"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
              allowfullscreen
            />
          </div>
        </div>
      </section>

      <!-- Content -->
      <section class="rounded-2xl border border-gray-200 bg-white p-4 shadow-sm">
        <div class="mb-3 flex flex-col gap-3 sm:flex-row sm:items-start sm:justify-between">
          <div>
            <h3 class="text-sm font-semibold text-gray-900">Content</h3>
            <p class="mt-1 text-xs text-gray-500">
              Use the editor to format text, insert images, and build the page content.
            </p>
          </div>

          <!-- Edit / Cancel toggle -->
          <UiButton
            class="bg-maroon text-white hover:opacity-90"
            type="button"
            @click="$emit('toggle-edit')"
          >
            {{ isEditing ? 'Cancel' : 'Edit Content' }}
          </UiButton>
        </div>

        <!-- PREVIEW -->
        <div
          v-if="!isEditing"
          class="cet-content prose max-w-none rounded-xl border border-gray-200 bg-white p-4"
          v-html="contentModel"
        />

        <!-- EDITOR -->
        <div v-else class="cet-content prose max-w-none rounded-xl border border-gray-200 bg-white p-4">
          <UiTiptapEditor
            v-model="contentModel"
            :editing="isEditing"
            @image-upload="imageUploadHandler"
          />
        </div>

        <!-- Save bar -->
        <div class="mt-4 flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
          <div class="text-sm">
            <span v-if="!isDirty" class="text-gray-400">No changes</span>
            <span v-else class="font-medium text-amber-700">Unsaved changes</span>
          </div>

          <div class="flex items-center justify-end gap-2">
            <UiButton
              type="button"
              variant="outline"
              :disabled="(!isDirty && !pendingCoverPreview) || saving"
              @click="$emit('toggle-edit')"
            >
              {{ isEditing ? 'Cancel' : 'Close' }}
            </UiButton>

            <UiButton
              class="bg-maroon text-white hover:opacity-90 disabled:opacity-50"
              type="button"
              :disabled="(!isDirty && !pendingCoverPreview) || saving"
              @click="$emit('save')"
            >
              {{ saving ? 'Saving…' : 'Save Changes' }}
            </UiButton>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import UiTiptapEditor from '@/components/UiTiptapEditor.vue'
import UiSingleImageUpload from '@/components/Admin/UiSingleImageUpload.vue'

type NoticeType = 'success' | 'error'
interface Notice {
  type: NoticeType
  title: string
}

const props = withDefaults(
  defineProps<{
    /** Saved cover image URL from Firestore */
    coverImageUrl?: string
    /** Unsaved local preview URL (from URL.createObjectURL) */
    pendingCoverPreview?: string
    /** Current HTML content */
    content: string
    /** Current video URL (optional) */
    videoUrl?: string
    /** Is the editor in editing mode? (parent controls) */
    isEditing: boolean
    /** Are there unsaved changes? (parent computed) */
    isDirty: boolean
    /** Optional saving flag for button label */
    saving?: boolean
    /** Show video field or not */
    showVideoField?: boolean
    /** Label + hint + placeholder for video input */
    videoLabel?: string
    videoHint?: string
    videoPlaceholder?: string
    /** Handler passed down to Tiptap for image uploads */
    imageUploadHandler?: (file: File) => Promise<string>
    /** Optional notice banner (success / error) */
    notice?: Notice | null
  }>(),
  {
    coverImageUrl: '',
    pendingCoverPreview: '',
    videoUrl: '',
    saving: false,
    showVideoField: true,
    videoLabel: 'Promotional Video (YouTube/Vimeo)',
    videoHint: 'Leave this blank if there is no video for this page.',
    videoPlaceholder: 'https://www.youtube.com/watch?v=...',
    imageUploadHandler: undefined,
    notice: null,
  },
)

const emit = defineEmits<{
  (e: 'update:content', value: string): void
  (e: 'update:videoUrl', value: string): void
  (e: 'cover-change', event: Event): void
  (e: 'toggle-edit'): void
  (e: 'save'): void
  (e: 'clear-notice'): void
}>()

/** What to show in the cover preview box */
const coverPreviewUrl = computed(
  () => props.pendingCoverPreview || props.coverImageUrl || '',
)

/** v-model bridge for content */
const contentModel = computed({
  get: () => props.content ?? '',
  set: (val: string) => emit('update:content', val),
})

/** v-model bridge for video URL */
const videoModel = computed({
  get: () => props.videoUrl ?? '',
  set: (val: string) => emit('update:videoUrl', val),
})

/** Clear the video field quickly */
function clearVideo() {
  videoModel.value = ''
}

/** Normalized embed URL for previewing the video */
const normalizedVideoEmbedUrl = computed(() => {
  const raw = videoModel.value?.trim()
  if (!raw) return ''

  try {
    const u = new URL(raw)

    // YouTube handling
    if (u.hostname.includes('youtube.com') || u.hostname.includes('youtu.be')) {
      let videoId = ''

      if (u.hostname.includes('youtu.be')) {
        // https://youtu.be/VIDEOID
        videoId = u.pathname.replace('/', '')
      } else {
        // https://www.youtube.com/watch?v=VIDEOID
        videoId = u.searchParams.get('v') || ''
      }

      if (videoId) return `https://www.youtube.com/embed/${videoId}`
      return raw
    }

    // For other providers (Vimeo, etc.), just return raw URL
    return raw
  } catch {
    return raw
  }
})
</script>

<style scoped>
.bg-maroon {
  background-color: #740505;
}

/* Keep editor look consistent with other admin pages */
.ProseMirror {
  outline: none !important;
}

.EditorContent {
  border: 1px solid #e5e7eb;
  border-radius: 0.75rem;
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

/* tiny transition for notice */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.15s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>

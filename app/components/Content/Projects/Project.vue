<script setup lang="ts">
  import { TransitionRoot, TransitionChild, Dialog, DialogPanel, DialogTitle } from "@headlessui/vue";
  import { XMarkIcon, ArrowUpRightIcon, LinkIcon } from "@heroicons/vue/20/solid";
  import GitHub from "@/assets/icons/GitHub.vue";
  const { t } = useI18n();

  const isOpen = ref(false);

  interface Repository {
    label: string;
    url: string;
  }

  function closeModal() {
    isOpen.value = false;
  }
  function openModal() {
    isOpen.value = true;
  }

  defineProps<{
    stack: string[];
    image?: string;
    index: number;
    repositories?: Repository[];
  }>();
</script>

<template>
  <div
    class="bg-charcoal-gray/40 hover:bg-charcoal-gray/60 mb-10 cursor-pointer rounded-lg p-5"
    aria-label="click to view more"
    @click="openModal"
  >
    <div class="flex flex-col items-start md:flex-row">
      <img :src="image" alt="Project image" class="mb-4 max-h-64 w-full rounded-md object-contain md:mr-4 md:mb-0 md:w-1/3" />
      <div class="md:w-2/3">
        <h2 class="mb-2 flex justify-between text-xl font-bold">
          {{ t(`projects.${index}.title`) }}
          <ArrowUpRightIcon class="text-light-gray h-5 w-5 hover:text-white" />
        </h2>
        <p class="text-light-gray">
          {{ t(`projects.${index}.description`) }}
        </p>

        <div class="mt-3 flex flex-wrap gap-2">
          <div
            class="bg-dark-turquoise/70 text-light-gray flex items-center rounded-full px-2 py-1 text-xs leading-4 font-medium"
            v-for="(tech, tIndex) in stack"
          >
            {{ t(`projects.${index}.stack.${tIndex}`) }}
          </div>
        </div>
      </div>
    </div>
  </div>

  <TransitionRoot appear :show="isOpen" as="template">
    <Dialog as="div" @close="closeModal" class="relative z-10">
      <TransitionChild
        as="template"
        enter="duration-300 ease-out"
        enter-from="opacity-0"
        enter-to="opacity-100"
        leave="duration-200 ease-in"
        leave-from="opacity-100"
        leave-to="opacity-0"
      >
        <div class="fixed inset-0 bg-black/25" />
      </TransitionChild>

      <div class="fixed inset-0 overflow-y-auto">
        <div class="flex min-h-full items-center justify-center p-4 text-center">
          <TransitionChild
            as="template"
            enter="duration-300 ease-out"
            enter-from="opacity-0 scale-95"
            enter-to="opacity-100 scale-100"
            leave="duration-200 ease-in"
            leave-from="opacity-100 scale-100"
            leave-to="opacity-0 scale-95"
          >
            <DialogPanel
              class="bg-turquoise w-full max-w-4xl transform overflow-hidden rounded-2xl p-6 text-left align-middle shadow-xl transition-all"
            >
              <DialogTitle as="h3" class="text-charcoal-gray flex flex-row justify-end text-lg leading-6 font-bold">
                <button type="button" class="text-dark-turquoise hover:text-teal-blue focus:outline-none" @click="closeModal">
                  <span class="sr-only">Close</span>
                  <XMarkIcon class="mr-1 h-6 w-6" aria-hidden="true" />
                </button>
              </DialogTitle>

              <div class="mt-2 flex flex-col items-start md:flex-row">
                <img :src="image" alt="Project image" class="mb-4 w-full rounded-md object-contain md:mr-4 md:mb-0 md:w-2/3" />

                <div class="text-charcoal-gray md:w-1/3">
                  <h2 class="mb-2 text-xl font-bold">{{ t(`projects.${index}.title`) }}</h2>
                  <div class="mb-4 flex flex-wrap items-center gap-3">
                    <a
                      v-for="repository in repositories"
                      :key="repository.url"
                      class="text-dark-turquoise hover:text-teal-blue inline-flex items-center gap-1"
                      :href="repository.url"
                      target="_blank"
                      rel="noopener noreferrer"
                      :aria-label="`${repository.label} repository on GitHub (opens in a new tab)`"
                      :title="`${repository.label} repository on GitHub`"
                    >
                      <GitHub />
                      <span class="text-sm font-medium">{{ repository.label }}</span>
                    </a>
                    <a
                      v-if="t(`projects.${index}.demo`) !== `projects.${index}.demo`"
                      class="text-dark-turquoise hover:text-teal-blue"
                      :href="t(`projects.${index}.demo`)"
                      target="_blank"
                      rel="noopener noreferrer"
                      aria-label="Project Demo (opens in a new tab)"
                      title="Demo"
                    >
                      <LinkIcon class="h-6 w-6" aria-hidden="true" />
                    </a>
                  </div>

                  <div class="mt-3 mb-3 flex flex-wrap gap-2">
                    <div
                      class="bg-teal-blue/90 text-light-gray flex items-center rounded-full px-2 py-1 text-xs leading-4 font-medium"
                      v-for="(tech, tIndex) in stack"
                    >
                      {{ t(`projects.${index}.stack.${tIndex}`) }}
                    </div>
                  </div>

                  <p>
                    {{ t(`projects.${index}.description`) }}
                  </p>
                </div>
              </div>

              <div class="text-charcoal-gray mt-4">
                <p>{{ t(`projects.${index}.details`) }}</p>
              </div>
            </DialogPanel>
          </TransitionChild>
        </div>
      </div>
    </Dialog>
  </TransitionRoot>
</template>
